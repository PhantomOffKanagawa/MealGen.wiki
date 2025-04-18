# Frontend Architecture

This document explains the architecture of the MealGen frontend application, built with Next.js 15 using the App Router pattern.

## Overview

The MealGen frontend is a modern React application built with Next.js, TypeScript, and Material UI. It follows a component-based architecture with clear separation of concerns between UI components, logic, and data access.

## Key Technologies

- **Next.js**: React framework with App Router for file-based routing
- **TypeScript**: For type safety and improved developer experience
- **Material UI**: Component library for consistent design
- **React Context API**: For global state management
- **Apollo Client**: For data fetching and real-time updates
- **DnD Kit**: For drag-and-drop functionality

## Application Structure

The frontend follows the Next.js App Router convention, with pages defined in the `app` directory:

```
src/
├── app/             # Next.js App Router pages
│   ├── auth/        # Authentication page
│   ├── ingredients/ # Ingredients management page
│   ├── meals/       # Meals management page
│   ├── meal-plans/  # Meal planning page
│   ├── layout.tsx   # Root layout component
│   └── page.tsx     # Home page component
├── components/      # Reusable React components
├── context/         # React context providers
├── services/        # API and data services
└── utils/           # Utility functions and configuration
```

## Page Structure

Each page in the application follows a similar structure:

1. **Data Fetching**: Loading data from the API using GraphQL
2. **State Management**: Managing page-specific state
3. **Event Handlers**: Functions to handle user interactions
4. **UI Rendering**: The component's visual presentation

Example simplified page structure:

```tsx
// ingredients/page.tsx
"use client";

import React, { useState, useEffect } from "react";
import { Container, Box, Alert, useTheme } from "@mui/material";
import { useAuth } from "../../context/AuthContext";
import graphqlClient from "../../services/graphql";
import {
  getAllIngredients,
  Ingredient,
} from "../../services/ingredientService";
import PageHeader from "@/components/PageHeader";
import DataTable from "@/components/DataTable";

const IngredientsPage: React.FC = () => {
  // Authentication state
  const { user, loading } = useAuth();
  const theme = useTheme();

  // State variables for tracking user data
  const [ingredients, setIngredients] = useState<Ingredient[]>([]);
  const [currentIngredient, setCurrentIngredient] =
    useState<Ingredient>(defaultIngredient);

  // State variables for managing loading, error, and dialog states
  const [pageLoading, setPageLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [openDeleteDialog, setOpenDeleteDialog] = useState(false);

  // Fetch ingredients when the component mounts or when loading state changes
  useEffect(() => {
    if (!loading && isMounted) {
      fetchIngredients();
    }
  }, [loading, isMounted]);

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

  // Event handlers
  const handleOpenForm = (ingredient?: Ingredient) => {
    // Logic for opening form dialog
  };

  const handleSubmit = async (e: React.FormEvent) => {
    // Logic for form submission
  };

  // JSX for page rendering
  return <>{/* Page content */}</>;
};

export default IngredientsPage;
```

## Component Architecture

Components in MealGen follow a hierarchy:

1. **Page Components**: Top-level components in the pages directory that are direct views
2. **Shared Components**: Reusable components across multiple features
3. **Page Components**: Components specific to a page (e.g., meal editor)
4. **Feature Components**: Components that encapsulate specific functionality (e.g., dnd components)
5. **UI Components**: Low-level presentational components

### Component Design Principles

- **Single Responsibility** - Each component handles one specific aspect of the UI
- **Composition over Inheritance** - Complex UIs are built by composing smaller components
- **Reusability** - Generic components are designed for reuse across the application
- **Consistent Design** - Material UI provides a cohesive visual language
- **Domain-Driven Design** - Components are organized by domain (e.g., ingredients, meals, meal plans)

> ![NOTE]
> You can find more details about the state management in the [State Management](./State-Management) document.

## State Management

State management is done at a global, page, and component level. It focuses on following certain principles to ensure a clean and maintainable architecture:

- **Separation of Concerns** - Using different tools for different state management needs
- **Real-time Data with GraphQL Subscriptions** - Implementing live updates in a React application
- **Reusability** - Generic components are designed for reuse across the application

> ![NOTE]
> You can find more details about the state management in the [State Management](./State-Management) document.

## Data Fetching

Data fetching is abstracted into service modules:

```tsx
// services/ingredientService.ts
import { ApolloClient, gql, NormalizedCacheObject } from "@apollo/client";

// Types
export interface Ingredient {
  _id: string;
  userId: string;
  name: string;
  quantity: number;
  unit: string;
  macros: {
    calories: number;
    protein: number;
    carbs: number;
    fat: number;
  };
  price: number;
}

// GraphQL Queries and Mutations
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

// API functions
export const getAllIngredients = async (
  graphqlClient: ApolloClient<NormalizedCacheObject>,
  user: any
) => {
  try {
    const response = await graphqlClient.query({
      query: GET_ALL_INGREDIENTS_QUERY,
      variables: {
        filter: { userId: user?._id || "" },
      },
      fetchPolicy: "no-cache",
    });
    return response.data.ingredientByUserId;
  } catch (error) {
    console.error("Error fetching ingredients:", error);
    throw error;
  }
};
```

> [!NOTE]
> You can find more details about the data fetching in the [API Integration](./API-Integration) document.

## Routing and Navigation

MealGen uses Next.js App Router for file-based routing:

```
app/
├── auth/
│   └── page.tsx     # URL: /auth
├── ingredients/
│   └── page.tsx     # URL: /ingredients
├── meals/
│   └── page.tsx     # URL: /meals
├── meal-plans/
│   └── page.tsx     # URL: /meal-plans
└── page.tsx         # URL: /
```

Navigation between routes is handled using Next.js `Link` component and the `useRouter` hook:

```tsx
// Link component
import Link from "next/link";

<Button component={Link} href="/ingredients">
  Manage Ingredients
</Button>;

// Programmatic navigation
import { useRouter } from "next/navigation";

const router = useRouter();
router.push("/");
```

## Protected Routes

Route protection is implemented using an `AuthGuard` component:

> [!NOTE]
> As noted in [Authentication Systems](./Authentication-Systems), the logic for protecting routes and specifically when to display different elements gets pretty heady. This was done to ensure minimal flickering and a maximally smooth experience.

#### Simplified AuthGuard Implementation:

```tsx
// components/AuthGuard.tsx
import { useEffect } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "@/context/AuthContext";

interface AuthGuardProps {
  children: React.ReactNode;
  requireAuth?: boolean;
}

const AuthGuard: React.FC<AuthGuardProps> = ({
  children,
  requireAuth = true,
}) => {
  const { user, loading } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (!loading) {
      if (requireAuth && !user) {
        router.push("/auth");
      }

      if (!requireAuth && user) {
        router.push("/");
      }
    }
  }, [loading, user, router, requireAuth]);

  if (loading) {
    return null;
  }

  if ((requireAuth && user) || (!requireAuth && !user)) {
    return <>{children}</>;
  }

  return null;
};
```

The `AuthGuard` is applied in the root layout:

```tsx
// app/layout.tsx
import { AuthProvider } from "@/context/AuthContext";
import AuthGuard from "@/components/AuthGuard";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          <AuthGuard>{children}</AuthGuard>
        </AuthProvider>
      </body>
    </html>
  );
}
```

## UI Framework Integration

Material UI is integrated with Next.js for consistent styling:

```tsx
// utils/theme.ts
import { ThemeOptions, createTheme } from "@mui/material/styles";

export const themeOptions: ThemeOptions = {
  palette: {
    mode: "dark",
  },
};

export const theme = createTheme(themeOptions);
```

The theme is applied in the root layout:

```tsx
// app/layout.tsx
import { ThemeProvider } from "@mui/material/styles";
import { theme } from "@/utils/theme";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider theme={theme}>{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

> [!NOTE]
> The custom theme was kept simple but definitely could be expanded to include more customizations. Most components already derive their color from the theme so it is easy to add more colors and styles as needed.

## Drag and Drop System

The drag-and-drop functionality is implemented using DnD Kit library:

> [!NOTE]
> Drag and drop was pretty difficult to implement so I reccomend using the DnD Kit documentation or looking at the specific [Drag and Drop Meal Plan](./Drag-and-Drop-System) document for more details.

## Error Handling

Error handling is implemented at multiple levels:

### 1. API Error Handling

```tsx
// Service error handling
export const getAllIngredients = async (
  graphqlClient: ApolloClient<NormalizedCacheObject>,
  user: any
) => {
  try {
    const response = await graphqlClient.query({
      query: GET_ALL_INGREDIENTS_QUERY,
      variables: {
        filter: { userId: user?._id || "" },
      },
      fetchPolicy: "no-cache",
    });
    return response.data.ingredientByUserId;
  } catch (error) {
    // Log any errors that occur during the fetch operation
    console.error("Error fetching ingredients:", error);
    throw error;
  }
};
```

### 2. Page-level Error Handling

```tsx
// Page error handling
const fetchIngredients = async () => {
  try {
    setPageLoading(true);
    const data = await getAllIngredients(graphqlClient, user);
    setIngredients(data || []);
    setError(null);
  } catch (err) {
    // Handle any errors that occur during the fetch
    setError("Failed to load ingredients. Please try again later.");
    console.error(err);
  } finally {
    setPageLoading(false);
  }
};
```

### 3. UI Error Feedback

```tsx
// Error display in UI
{
  // ...
  error ? (
    <Alert severity="error" sx={{ my: 2 }}>
      {error}
    </Alert>
  ) : // ...
}
```

## Loading States

Loading states are managed consistently throughout the application:

```tsx
// Page loading state
const [pageLoading, setPageLoading] = useState(true);

// Loading indicator component
{pageLoading ? (
  <LoadingStateDisplay />
) : (
  // Main content
)}
```

## Responsive Design

The application is somewhat responsive, adapting to different screen sizes:

> [!NOTE]
> The responsive design is not fully implemented but the Material UI Grid system is used to create a responsive layout. Responsive design is an important next step but didn't make it into the MVP.

```tsx
// Responsive design with Material UI
<Grid
  container
  spacing={2}
  direction={{ xs: "column", md: "row" }}
  sx={{
    padding: { xs: 2, md: 4 },
    flexWrap: { xs: "nowrap", md: "wrap" },
  }}
>
  <Grid size={{ xs: 12, md: 6, lg: 4 }}>{/* Content */}</Grid>
</Grid>
```

## Performance Optimization

Several techniques are used to optimize performance:

1. **Dynamic Imports**: Loading components only when needed

   ```tsx
   const MealEditDialog = dynamic(
     () => import("@/components/meals/MealEditDialog"),
     { ssr: false }
   );
   ```

2. **Client-Side Rendering**: For interactive components

   ```tsx
   "use client";

   // Component implementation
   ```

3. **Memoization**: Preventing unnecessary rerenders

   ```tsx
   const memoizedFunction = useCallback(() => {
     // Function implementation
   }, [dependencies]);
   ```

## Key Takeaways

The frontend architecture demonstrates several important concepts:

1. **Next.js App Router**: Modern routing approach with file-system based routing
2. **Component-Based Architecture**: Building UIs from reusable pieces
3. **TypeScript Integration**: Type safety throughout the application
4. **Material UI Customization**: Theming and component customization
5. **React Hooks**: Using hooks for state management and side effects
6. **GraphQL Client Integration**: Consuming GraphQL APIs from React
7. **Drag and Drop UIs**: Complex interactive interfaces with DnD Kit
