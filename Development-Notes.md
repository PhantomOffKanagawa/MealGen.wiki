# Development Notes

This document outlines the key design decisions, architectural choices, and development philosophies that guided the creation of MealGen.

## Design Philosophy

### Visual Design

MealGen was developed with a fun, cyber-punky neon aesthetic that balances usability while maintaining visual appeal. Key design decisions include:

1. **Neon Glow Aesthetic** – The UI features vibrant neon colors with glowing effects, using bold highlights and glowing accents to create a cyberpunk-inspired look. Elements such as buttons, cards, and navigation bars utilize outer glows and saturated hues to achieve a visually striking, eye catching look.

2. **Semantic Color System** – Color choices are mapped to a context. Each color from the material palette is associated with an action or area and that color is as consistent as possible with that idea.

3. **Subtle Animation** - Subtle animations were implemented to provide feedback and enhance the user experience without being distracting. Hover effects, transitions, and loading states all add to the feel.

4. **Color Cohesion** - The design is made so colors are consistent to each page. The header changes to match the page, the login if overlayed on a page matches the color of the page, and the meal planning page has a different color scheme than the ingredient management page. This helps users identify where they are in the application and what they are doing.

### Interactive Experience

The interactive elements of the application were designed with specific goals in mind:

1. **Drag and Drop Interface** - The meal planning interface was built using a drag-and-drop paradigm to create an intuitive, tactile experience. This approach reduces the learning curve and makes the planning process feel more natural and engaging.

2. **Live Editing** - Implemented a "Live Edit" mode that saves changes automatically as users interact with the interface, allowing for a seamless planning experience without frequent manual saving. This also enhances the real-time collaboration features.

3. **Real-time Collaboration** - The application supports real-time updates across multiple devices using GraphQL subscriptions, allowing users to see changes made on other devices immediately.

4. **Immediate Feedback** - Nutritional calculations update in real-time as users add or remove items from their meal plans, providing immediate feedback on the nutritional profile of their meals.

## Development Approach

### Code Organization

The codebase was organized with these principles in mind:

1. **Component-Based Architecture** - The frontend was built using a component-based approach, with reusable components organized by function and domain.

2. **Domain-Driven Design** - Backend services were organized around domains (users, ingredients, meals, meal plans), with clear boundaries between different parts of the system.

3. **Separation of Concerns** - Clear separation between UI components, data fetching, state management, and business logic.

### Technical Decisions

Several key technical decisions shaped the development of MealGen:

1. **Next.js with App Router** - Chosen for its performance benefits, built-in API routes, and modern React features like server components. The App Router pattern provides intuitive routing and layout nesting.

2. **GraphQL over REST** - Besides being a requirement, graphql offered flexible data fetching, type safety, and real-time capabilities through subscriptions. GraphQL allows clients to request exactly the data they need, reducing over-fetching.

3. **MongoDB with Mongoose** - Besides being another requirement, NoSQL database chosen for its flexibility with evolving schemas and natural fit for JavaScript object models. Mongoose provides a structured way to interact with MongoDB.

4. **Material UI Framework** - Used for its comprehensive component library, consistent design language, and robust theming capabilities. MUI accelerated development while maintaining a professional aesthetic.

5. **DnD Kit** - Selected over other drag-and-drop libraries for its performance, accessibility features, and flexible API that supported our complex meal planning interface.

6. **JWT Authentication** - Implemented for secure, stateless authentication that works well with both HTTP and WebSocket connections.

7. **Apollo Client & Server** - Chosen for its robust GraphQL implementation, excellent caching capabilities, and support for subscriptions.

### Performance Considerations

Performance was a key focus during development:

1. **Optimistic UI Updates** - Implemented to provide a responsive feel even when network operations are in progress.

2. **Efficient Re-renders** - Used React hooks like `useMemo` and `useCallback` to prevent unnecessary re-renders, especially in the drag-and-drop interface.

3. **Debouncing** - Applied to frequent operations like quantity changes and live editing to reduce server load and improve performance.

4. **GraphQL Caching** - Leveraged Apollo Client's caching capabilities to reduce redundant network requests.

## Lessons Learned

Throughout the development process, several valuable lessons were learned:

> [!NOTE]
> Real-time collaboration and drag-and-drop functionality were particularly challenging but rewarding to implement. Even know the implementation isn't completely uniform and further thought on how actions such as deleting an ingredient in a meal and a meal plan need to be ideated on.

1. **Real-time Complexity** - Implementing real-time features introduced complexity around conflict resolution and state synchronization. The solution involved careful management of client IDs and event sourcing patterns.

2. **Drag-and-Drop Challenges** - The drag-and-drop interface required significant effort to optimize for performance and to handle edge cases like drag cancellation and nested drop targets. The DnD Kit library provided a solid foundation, but custom logic was needed to handle specific use cases. The ultimate solution was to start with a super simple example and work back up to the editor.

3. **GraphQL Learning Curve** - While GraphQL provided significant advantages, it also introduced complexity in schema design and resolver implementation. It required multiple migrations to alternative packages but ultimately led to a more flexible and powerful API.

4. **State Management Trade-offs** - The hybrid approach to state management (Apollo Cache + Context API) worked well but required careful coordination to ensure consistency between local UI state and server data.

## Future Development Directions

Based on the current implementation, several directions for future enhancement have been identified:

1. **Advanced Meal Planning AI** - Implementing machine learning algorithms to suggest meal plans based on nutritional goals and preferences. Or more simply it could be a simple linear problem solver that takes in a set of meals and a set of constraints and returns the best meal plan.

2. **Enhanced Collaboration** - Adding features for multiple users to collaborate on meal plans, including commenting and change tracking.

3. **Offline Support** - Implementing service workers and offline caching to allow basic functionality without an internet connection.

4. **Recipe Integration** - Expanding the system to include detailed recipes and cooking instructions associated with meals.

5. **Shopping List Generation** - Adding the ability to generate shopping lists based on meal plans, with integration to online grocery services.

6. **Expanded Nutrition Analysis** - Including more detailed nutritional data and visualization tools for deeper analysis of meal plans.