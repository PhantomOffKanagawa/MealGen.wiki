# API Integration

This document explains how the MealGen frontend communicates with the backend GraphQL API.

## Overview

MealGen uses Apollo Client to integrate with the GraphQL API, providing a robust mechanism for data fetching, mutations, and real-time updates through subscriptions. This approach enables type-safe API interactions and efficient data caching. Dedicated service files abstract the API operations, keeping the components clean and focused on rendering.

## Apollo Client Setup

The Apollo Client is configured to have a shared websocket and http endpoint for ease of coding. This is done with a split link that redirects none subscriptions from the websocket endpoint. \
The Apollo Client configuration is centralized in `src/services/graphql.ts`:

```typescript
// Configuration of Apollo Client with HTTP, WebSocket, and authentication
// GraphQL endpoint URL, default to http://localhost:4000/graphql if not provided in environment variables
const endpoint =
  process.env.NEXT_PUBLIC_GRAPHQL_ENDPOINT || "http://localhost:4000/graphql";
const ws_endpoint =
  process.env.NEXT_PUBLIC_GRAPHQL_WS_ENDPOINT || "ws://localhost:4000/graphql";

// Generate a unique client ID for this browser session
export const CLIENT_ID = uuidv4();

// Create an HTTP Link instance for Apollo Client with headers
const httpLink = new HttpLink({
  uri: endpoint,
  credentials: "include",
});

// Create a WebSocket client instance for subscriptions
const wsLink = new GraphQLWsLink(
  createClient({
    url: ws_endpoint,
    connectionParams: async () => {
      const token =
        typeof window !== "undefined"
          ? localStorage.getItem("auth_token")
          : null;
      return { token, clientId: CLIENT_ID };
    },
    on: {
      connected: () => console.log("WebSocket connected"),
      closed: () => console.log("WebSocket disconnected"),
      error: (err) => console.error("WebSocket error:", err),
    },
  }),
);

const splitLink = split(
  ({ query }) => {
    const definition = getMainDefinition(query);
    return (
      definition.kind === "OperationDefinition" &&
      definition.operation === "subscription"
    );
  },
  wsLink,
  httpLink,
);

const graphqlClient = new ApolloClient({
  link: splitLink,
  cache: new InMemoryCache(),
  credentials: "include", // Include cookies in the request
  headers: {}, // Default headers
});
```

## GraphQL Operations

The application's GraphQL operations are organized by domain in dedicated service files:

- `src/services/authService.ts`
- `src/services/ingredientService.ts`
- `src/services/mealService.ts`
- `src/services/mealPlanService.ts`

### GraphQL Queries

Queries are defined using the gql tag and used with custom functions on top of the ApolloClient instance:

```typescript
// Example from ingredientService.ts
const GET_ALL_INGREDIENTS_QUERY = gql`
  query IngredientByUserId($filter: FilterFindManyIngredientInput) {
    ingredientByUserId(filter: $filter) {
      userId
      name
      quantity
      unit
      macros {
        calories
        protein
        carbs
        fat
      }
      price
      _id
    }
  }
`;

// Function to fetch all ingredients for a user
// This function takes a GraphQL client and a user object as parameters
export const getAllIngredients = async (
  graphqlClient: ApolloClient<NormalizedCacheObject>,
  user: any,
) => {
  try {
    // Fetch all ingredients for the user using the GraphQL client
    // The query is executed with the user's ID as a filter
    // The fetchPolicy is set to 'no-cache' to ensure fresh data is fetched from the server
    const response = await graphqlClient.query({
      query: GET_ALL_INGREDIENTS_QUERY,
      variables: {
        filter: { userId: user?._id || "" },
      },
      fetchPolicy: "no-cache",
    });
    // Return the list of ingredients for the user
    return response.data.ingredientByUserId;
  } catch (error) {
    // Log any errors that occur during the fetch operation
    console.error("Error fetching ingredients:", error);
    throw error;
  }
};
```

### GraphQL Mutations

Mutations are defined similarly and used with a similar custom method:

> [!NOTE]
> With the exception of useSubscription, all API calls are made in service files. This is to keep the components clean and focused on rendering.

```typescript
// GraphQL mutation to delete an ingredient
const DELETE_INGREDIENT_MUTATION = gql`
  mutation IngredientRemoveOne($filter: FilterRemoveOneIngredientInput) {
    ingredientRemoveOne(filter: $filter) {
      recordId
    }
  }
`;

// Function to delete an ingredient
// This function takes a GraphQL client, an ingredient ID, and a user ID as parameters
export const deleteIngredient = async (
  graphqlClient: ApolloClient<NormalizedCacheObject>,
  id: string,
  userId: string,
) => {
  try {
    // Send delete request with the ingredient ID and user ID
    const response = await graphqlClient.mutate({
      mutation: DELETE_INGREDIENT_MUTATION,
      variables: {
        filter: {
          _id: id,
          userId: userId,
        },
      },
    });
    // Return the deleted ingredient record ID
    return response.data.ingredientRemoveOne.recordId;
  } catch (error) {
    // Log any errors that occur during the deletion operation
    console.error("Error deleting ingredient:", error);
    throw error;
  }
};
```

### GraphQL Subscriptions

Subscriptions enable real-time updates and are used with the useSubscription hook:

```typescript
// GraphQL subscription to listen for updated ingredients
export const INGREDIENT_UPDATED = gql`
  subscription Subscription($userId: MongoID!) {
    ingredientUpdated(userId: $userId) {
      ingredientUpdated {
        userId
        name
        quantity
        unit
        macros {
          calories
          protein
          carbs
          fat
        }
        price
        _id
      }
      sourceClientId
    }
  }
`;

// In a component:
useSubscription(INGREDIENT_UPDATED, {
    // Explicitly provide the client instance
    client: graphqlClient,
    // Need users ID to subscribe to updates
    skip: !user?._id,
    // Pass the user ID to the subscription
    variables: { userId: user?._id },
    // On receiving data from the subscription
    onData: ({ data }) => {
      // Data handling
  }
});
```

## Authentication Integration

API requests include authentication tokens for protected operations:

> [!NOTE]
> There are a number of layers between the user's view and the information in the database to ensure that only an authenticated user can use the API and that they can only use it to get their own information.

> [!NOTE]
> This function acts to attach the token to the headers of requests through the Apollo Client.

```typescript
// Function to set the authentication token in the GraphQL client headers and localStorage
export const setAuthToken = (token: string | null) => {
  if (token) {
    // If a token is provided, set the Authorization header with the token
    graphqlClient.setLink(
      split(
        ({ query }) => {
          const definition = getMainDefinition(query);
          return (
            definition.kind === "OperationDefinition" &&
            definition.operation === "subscription"
          );
        },
        wsLink,
        new HttpLink({
          uri: endpoint,
          credentials: "include",
          headers: {
            Authorization: `Bearer ${token}`,
            "x-client-id": CLIENT_ID,
          },
        }),
      ),
    );
    // If running in a browser environment, store the token in localStorage
    if (typeof window !== "undefined") {
      localStorage.setItem("auth_token", token);
    }
  } else {
    // If no token is provided, remove the Authorization header
    graphqlClient.setLink(
      split(
        ({ query }) => {
          const definition = getMainDefinition(query);
          return (
            definition.kind === "OperationDefinition" &&
            definition.operation === "subscription"
          );
        },
        wsLink,
        new HttpLink({
          uri: endpoint,
          credentials: "include",
          headers: {},
        }),
      ),
    );
    // If running in a browser environment, remove the token from localStorage
    if (typeof window !== "undefined") {
      localStorage.removeItem("auth_token");
    }
  }
};
```

## Error Handling

The application implements consistent error handling for API operations:

```typescript
  // Function to fetch all ingredients from the server
  const fetchIngredients = async () => {
    try {
      // Loading while fetching data
      setPageLoading(true);
      // Try to get all ingredients and set them in state
      const data = await getAllIngredients(graphqlClient, user);
      setIngredients(data || []);
      setError(null);
    } catch (err) {
      // Handle any errors that occur during the fetch
      setError("Failed to load ingredients. Please try again later.");
      console.error(err);
    } finally {
      // Set loading to false after fetching data
      setPageLoading(false);
    }
  };
```

## Key Takeaways

The API integration in MealGen demonstrates several important concepts in modern frontend-backend communication:

1. **GraphQL Client Setup** - Configuration of Apollo Client with appropriate links
2. **Type-Safe API Interactions** - Using GraphQL with TypeScript for type safety
3. **Service Abstraction** - Creating a clean service layer for API operations
4. **Real-time Data with Subscriptions** - Implementing WebSocket-based GraphQL subscriptions
5. **Authentication Integration** - Adding auth tokens to API requests
6. **Error Handling** - Consistent approach to API error handling
7. **Data Caching** - Leveraging Apollo's cache for performance optimization

This approach provides a maintainable, type-safe, and efficient way to communicate with the backend API.
