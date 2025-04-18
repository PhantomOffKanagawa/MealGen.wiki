# Component System

This document explains the organization and implementation of the UI component system in MealGen.

## Overview

MealGen follows a component-based architecture using React and Material UI. The component system is designed to be modular, reusable, and consistent across the application.

## Component Organization

The components are organized in the `src/components/` directory:

```
components/
├── AuthGuard.tsx                 # Authentication wrapper component
├── DataTable.tsx                 # Reusable data table component
├── DeleteConfirmationDialog.tsx  # Generic delete confirmation dialog
├── Header.tsx                    # Application header
├── LoadingStateDisplay.tsx       # Loading state indicator
├── PageHeader.tsx                # Page title and action buttons
├── dnd/                          # Drag and drop components
│   ├── Column.tsx                    # Drag and drop column component
│   ├── DragDropMealPlanForm.tsx      # Meal plan builder with DnD
│   └── Item.tsx                      # Draggable item component
├── ingredients/                  # Ingredient-specific components
│   └── IngredientEditDialog.tsx      # Dialog for editing ingredients
├── meal-plans/                   # Meal plan components
│   ├── DeleteConfirmationDialog.tsx  # Meal plan deletion dialog
│   ├── GroupedItemsList.tsx          # Grouped items display
│   ├── ItemFormTabs.tsx              # Tabbed form for items
│   ├── MealPlanEditDialog.tsx        # Meal plan editing dialog
│   ├── MealPlanTable.tsx             # Meal plan data table
│   ├── NotificationSnackbar.tsx      # Notification component
│   └── NutritionTracker.tsx          # Nutrition tracking component
└── meals/                        # Meal-specific components
    └── MealEditDialog.tsx            # Dialog for editing meals
```

## Component Design Philosophy

The component system follows these principles:

1. **Single Responsibility** - Each component handles one specific aspect of the UI
2. **Composition over Inheritance** - Complex UIs are built by composing smaller components
3. **Reusability** - Generic components are designed for reuse across the application
4. **Consistent Design** - Material UI provides a cohesive visual language
5. **Domain-Driven Design** - Components are organized by domain (e.g., ingredients, meals, meal plans)

## Core Component Types

### Page Components

Located in `src/app/`, page components represent full pages in the application and are responsible for:
- Layout of the page
- Fetching required data
- Managing page-specific state
- Composing UI from smaller components

Example: `src/app/ingredients/page.tsx` manages the ingredients list page.

### Shared Components

Located directly in `src/components/`, shared components are reusable across multiple pages:

#### Data Display Components

- `DataTable.tsx` - Reusable table for displaying data with sorting, filtering
- `NutritionTracker.tsx` - Displays nutrition information in a standardized format

#### Layout Components

- `Header.tsx` - Application header with navigation
- `PageHeader.tsx` - Consistent page headers with title and actions

#### Utility Components

- `LoadingStateDisplay.tsx` - Standard loading indicator
- `AuthGuard.tsx` - Authentication boundary for protected routes
- `DeleteConfirmationDialog.tsx` - Reusable confirmation dialog

### Specialized Components

#### Meal Plan Components

- Contains all the components related to meal plan. Some are redundant to ingredients or meals but as the meal plan was highly specialized, they were kept separate.
- `DeleteConfirmationDialog.tsx` - Dialog for confirming meal plan deletion
- `GroupedItemsList.tsx` - Group Items display for meal plans
- `ItemFormTabs.tsx` - Item form with tabs for meal plans
- `MealPlanEditDialog.tsx` - Dialog for editing meal plans
- `MealPlanTable.tsx` - Table for displaying meal plans
- `NotificationSnackbar.tsx` - Snackbar for notifications
- `NutritionTracker.tsx` - Component for tracking nutrition

#### Form Components

- `./meals/MealEditDialog.tsx` - Modal dialog for creating/editing meals
- `./ingredients/IngredientEditDialog.tsx` - Modal dialog for creating/editing ingredients

#### Drag and Drop Components:

- `dnd/DragDropMealPlanForm.tsx` - Complex component for building meal plans
- `dnd/Column.tsx` - Represents a column in the drag and drop interface
- `dnd/Item.tsx` - Represents a draggable item

## Component Development Workflow

The component development process follows these steps:

1. **Identify Component Need** - Determine if a new component is needed or an existing one can be extended
2. **Design Component API** - Define props, events, and component behavior
3. **Implement Component** - Build the component
4. **Test Component** - Ensure the component works as expected
5. **Apply Styles** - Use Material UI for consistent styling

## Key Takeaways

The component system in MealGen demonstrates several important concepts in modern React development:

1. **Component-Based Architecture** - Building UIs from reusable components
2. **Material UI Integration** - Using a design system for consistent styling
3. **TypeScript with React** - Adding type safety to component props and state
4. **Component Composition** - Building complex UIs from simple building blocks
5. **Separation of Concerns** - Dividing UI logic from business logic
6. **Conditional Rendering** - Displaying different UIs based on state
7. **Form Handling in React** - Managing form state and validation

This approach results in a maintainable and scalable frontend architecture that can accommodate additional features with minimal refactoring.
