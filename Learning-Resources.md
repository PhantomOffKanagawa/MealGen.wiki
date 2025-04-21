# Learning Resources

This document provides a curated list of resources for understanding the technologies and libraries used in MealGen. These resources are valuable for developers who want to understand the implementation details or contribute to the project.

## Core Technologies

### Next.js

- [Next.js Official Documentation](https://nextjs.org/docs) - Comprehensive guide to Next.js features
- [Next.js App Router Documentation](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating) - Specific documentation for the App Router pattern used in this project
- [Next.js Authentication Documentation](https://nextjs.org/docs/app/building-your-application/authentication) - Guide to implementing authentication in Next.js
- [Learn Next.js](https://nextjs.org/learn) - Interactive tutorial for Next.js

### GraphQL

> [!NOTE]
> Cannot overstate how helpful GraphQL Compose Mongoose was for building the GraphQL API.

- [GraphQL Official Documentation](https://graphql.org/learn/) - Learning resources for GraphQL
- [GraphQL Subscriptions](https://graphql.org/learn/subscriptions/) - Guide to implementing subscriptions in GraphQL
- [GraphQL Compose](https://graphql-compose.github.io/) - Library for building GraphQL schemas in Node.js
- [GraphQL Compose Mongoose](https://graphql-compose.github.io/docs/plugins/plugin-mongoose.html) - Integration with Mongoose for MongoDB

### MongoDB & Mongoose

> [!NOTE]
> MongoDB was super easy to use as it fits well with the JSON paradigm and Mongoose made it even easier to work with MongoDB. Both Atlas and a local docker instance were used for development and both were essentially plug and play.

- [MongoDB Documentation](https://docs.mongodb.com/) - Official documentation
- [Mongoose Documentation](https://mongoosejs.com/docs/) - Official documentation for Mongoose
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/) - Guides for using MongoDB Atlas cloud service

### React

- [React Documentation](https://reactjs.org/docs/getting-started.html) - Official React documentation
- [React Hooks Reference](https://reactjs.org/docs/hooks-reference.html) - Guide to React hooks
- [React DevTools](https://react.dev/learn/react-developer-tools) - Browser extension for debugging React applications

## UI & Design

### Material UI (MUI)

> [!NOTE]
> The Material UI Theme used in MealGen is based on the "Dark" theme and is untouched as CSS variables were found to be easier for customization during rapid development with most themeing being default.

- [Material UI Documentation](https://mui.com/material-ui/getting-started/overview/) - Official MUI documentation
- [Material UI Theme Creator](https://bareynol.github.io/mui-theme-creator/) - Interactive tool for creating MUI themes
- [Material Design Examples](https://mui.com/material-ui/getting-started/templates/) - Pre-built templates and examples for comparison

### Drag and Drop

> [!NOTE]
> Previously I used pangea-dnd but switched to DnD Kit as pangea is going out of development. The drag-and-drop interface is a core part of the meal planning experience and really sells the experience.

> [!TIP]
> Drag and drop is really complex and hard to implement. I recommend using a library and building an agressively simplified version as a proof of concept. From there slowly working up to the final implementation is the way to go.

- [DnD Kit Documentation](https://docs.dndkit.com/) - Official documentation for the DnD Kit library used in MealGen
- [DnD Kit Examples](https://master--5fc05e08a4a65d0021ae0bf2.chromatic.com/) - Interactive examples of DnD Kit features
- [DnD Kit GitHub Repository](https://github.com/clauderic/dnd-kit) - Source code and issue tracking
- [Sortable Feature](https://docs.dndkit.com/presets/sortable) - Documentation for the sortable preset used in MealGen
- [React Quickstart](https://next.dndkit.com/react/quickstart) - Quickstart guide for using DnD Kit with React

## Data Management

### Apollo Client & Server

> [!TIP]
> The Apollo Client drastically simplifies writing queries as well as writing the code to use them. While it isn't quite a must, it is definitely worth considering.

- [Apollo Client Documentation](https://www.apollographql.com/docs/react/) - Guide to Apollo Client for React
- [Apollo Client DevTools](https://www.apollographql.com/docs/react/development-testing/developer-tooling/) - Browser extension for debugging Apollo Client

### GraphQL-Compose

> [!TIP]
> I know this was linked and stated above but I cannot overstate how much this helped development. This project took several (four) tries before this one finally clicked and it was entirely thanks to compose mongoose.

- [GraphQL Compose](https://graphql-compose.github.io/) - Library for building GraphQL schemas in Node.js
- [GraphQL Compose Mongoose](https://graphql-compose.github.io/docs/plugins/plugin-mongoose.html) - Integration with Mongoose for MongoDB
- [GraphQL-Compose Examples](https://github.com/graphql-compose/graphql-compose-examples) - Example implementations

## Authentication & Security

> [!NOTE]
> Bcrypt was taken from Web Development 1 but I still needed more to get the fully custom authentication with persistence and interaction with API done. JWT did the trick and while it was possibly another part from Web Development 1, relearning how to use it was a surprisingly good experience.

- [JWT Introduction](https://jwt.io/introduction) - Guide to JSON Web Tokens
- [Auth0 Blog on JWT](https://auth0.com/blog/json-web-token-signing-algorithms-overview/) - In-depth article on JWT signing algorithms
- [Bcrypt Documentation](https://www.npmjs.com/package/bcrypt) - Library for hashing passwords

## Real-time Features

> [!NOTE]
> This part sucked the most. Partly because it was the last feature added on top and partly because Web Sockets are finicky. But if you are implementing a real-time feature, I highly recommend learning as much as possible before implementing and following an existing solution. I mostly solved this myself and it was a pain.

- [GraphQL Subscriptions](https://www.apollographql.com/docs/react/data/subscriptions/) - Apollo Client documentation for subscriptions
- [WebSockets Documentation](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) - MDN guide to WebSockets
- [GraphQL-WS](https://github.com/enisdenjo/graphql-ws) - WebSocket implementation for GraphQL subscriptions

## Design Resources

- [Material Icons](https://mui.com/material-ui/material-icons/) - Icons used in MealGen
- [Dribbble Inspiration](https://dribbble.com/) - Design inspiration and UI examples
- [Material Design Guidelines](https://material.io/design) - Official Material Design guidelines (mostly for me to ignore)

## Performance Optimization

- [Apollo Client Performance](https://www.apollographql.com/docs/react/performance/performance/) - Tips for optimizing Apollo Client
- [Next.js Performance](https://nextjs.org/docs/pages/building-your-application/optimizing) - Guide to improving Next.js performance

This collection of resources is a part of the materials referenced in making MealGen. They are intended to help developers understand the technologies used and provide a foundation for future projects. On top of these, I also recommend--as surely is already done-- heavy searching of questions on Stack Overflow and other forums. The community is a great resource for learning and troubleshooting.