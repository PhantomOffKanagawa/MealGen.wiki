# Drag and Drop System

This document explains the implementation of the drag and drop functionality in MealGen, which is a core interactive feature for meal planning.

## Overview

MealGen implements a sophisticated drag and drop (DnD) system that allows users to visually organize meals and ingredients into customizable meal plan groups. The system provides an intuitive, interactive experience with real-time nutritional calculations and supports live editing with automatic saving.

## Technology Stack

The drag and drop functionality is built using:

- **DnD Kit** - A modular toolkit for building complex drag and drop interfaces
- **Material UI** - For consistent styling and visual feedback
- **TypeScript** - For type safety and improved developer experience
- **Custom Components** - Purpose-built components with glowing styling

## Component Architecture

The DnD system is composed of three main components:

1. **DragDropMealPlanForm** - The top-level component that manages the entire drag and drop interface
2. **Column** - Represents a droppable area like ingredient stores, meal stores, or meal plan groups
3. **Item** - Represents a draggable ingredient or meal with nutritional information

### Component Structure

```
components/dnd/
├── Column.tsx             # A droppable column for items (fixed or reorderable)
├── DragDropMealPlanForm.tsx # The main container and state management component
└── Item.tsx               # A draggable item with quantity controls and nutritional display
```

## Implementation Details

### DragDropMealPlanForm Component

The `DragDropMealPlanForm` component serves as the container for the entire drag and drop interface and manages the state for the meal planning system:

```tsx
const DragDropMealPlanForm: React.FC<DragDropMealPlanFormProps> = ({
  open,
  isEditing,
  loading,
  currentMealPlan,
  ingredients,
  meals,
  updatePending,
  onClose,
  onSubmit,
  onMealPlanChange,
}) => {
  // State for live edit mode toggle
  const [liveEditMode, setLiveEditMode] = useState(false);
  
  // States for columns, items, and quantities
  const [columns, setColumns] = useState<ColumnsState>(defaultColumns);
  const [items, setItems] = useState<ItemsState>(defaultItems);
  const [mealPlanOrder, setMealPlanOrder] = useState<string[]>([]);
  const [itemQuantities, setItemQuantities] = useState<ItemQuantities>({});
  
  // Use a ref for tracking the need to recalculate nutrition
  const needsNutritionUpdate = useRef(false);

  // Nutritional tracking
  const [totalNutrition, setTotalNutrition] = useState({
    calories: 0, protein: 0, carbs: 0, fat: 0, price: 0,
  });
  
  // Uses debounced function for live editing
  const debouncedSave = useCallback(
    debounce(() => {
      if (liveEditMode && initialized && !savingLiveEdit && hasMealPlanChanged()) {
        // Generate and save meal plan data...
        onSubmit(false);
      }
    }, 1500),
    [/* dependencies */]
  );
```

Key features of the `DragDropMealPlanForm` component:

1. **Dynamic Group Management** - Users can create, rename, and delete meal plan groups
2. **Live Edit Mode** - Changes can be automatically saved as they're made
3. **Real-time Nutritional Calculations** - Calculates totals for calories, macros, and price
4. **Responsive Layout** - Split view with meal plan groups on left, ingredient/meal stores on right
5. **Websocket Integration** - Automatically updates when new ingredients or meals are created by other users

### Column Component

The `Column` component represents a droppable & draggable area in the meal planning interface:

```tsx
export function Column({
  children,
  id,
  index,
  title,
  type,
  onTitleChange,
  onDelete,
}: ColumnProps) {
  const [isEditing, setIsEditing] = useState(false);
  const [editTitle, setEditTitle] = useState(title);
  const theme = useTheme();

  const isFixedStore = type === "ingredient-store" || type === "meal-store";

  const { ref } = useSortable({
    id,
    index,
    type: "column",
    collisionPriority: CollisionPriority.Low,
    accept: ["ingredient", "meal", "column", "item"],
    handle: isFixedStore ? undefined : null,
  });
```

Key features of the `Column` component:

1. **Visual Differentiation** - Different styling and icons for ingredient stores, meal stores, and meal plan groups
2. **Inline Editing** - Direct editing of group titles with keyboard support
3. **Nested Droppable Area** - Contains and arranges draggable items
4. **Empty State Handling** - Shows placeholder content when a column has no items

### Item Component

The `Item` component represents a draggable ingredient or meal:

```tsx
export function Item({
  id,
  index,
  column,
  type,
  name,
  macros,
  price,
  image,
  quantity = 1,
  unitQuantity = 1,
  unit = "g",
  onQuantityChange,
}: ItemProps) {
  const theme = useTheme();
  const { ref, isDragging } = useSortable({
    id,
    index,
    type: type,
    accept: ["ingredient", "meal"],
    group: column,
  });

  // Local quantity state that syncs with props
  const [itemQuantity, setItemQuantity] = useState(quantity);
  
  // Debounced quantity change notification
  const debouncedNotifyChange = useCallback(
    (newQuantity: number) => {
      if (debounceTimerRef.current) {
        clearTimeout(debounceTimerRef.current);
      }
      
      debounceTimerRef.current = setTimeout(() => {
        if (onQuantityChange) {
          onQuantityChange(id, newQuantity);
        }
        debounceTimerRef.current = null;
      }, 300); // 300ms debounce
    },
    [id, onQuantityChange],
  );
```

Key features of the `Item` component:

1. **Type-Specific Styling** - Different visual treatments for ingredients vs meals
2. **Interactive Quantity Controls** - When in meal plan columns, items show quantity controls
3. **Nutritional Display** - Shows calories, macros, and price information
4. **Visual Drag Feedback** - Special styling while being dragged
5. **Optimized Performance** - Uses debouncing to prevent excessive updates

> [!NOTE]
> The `Item` component is what dnd-kit calls scrollable. This means it is both a draggable and droppable component. It can be used to drag items from one column to another or reorder items within the same column.
> This is a powerful feature of dnd-kit that allows for complex interactions in a single component but requires careful management of state and events to ensure a smooth user experience.

## Data Flow and State Management

The drag and drop system implements a sophisticated data flow:

1. **Initialization**
   - On mount, item and column data structures are created from the meal plan data
   - Fixed columns for ingredients and meals are established
   - User-created meal plan groups are dynamically added

2. **Drag Operations**
   - The DnD Kit's `useSortable` hook manages drag state
   - The system tracks which items belong to which columns and their order
   - When dragging between columns, items are moved from one list to another
   - When dragging within a column, items are reordered

3. **Quantity Management**
   - Item quantities are tracked separately from the drag-drop positioning
   - Quantity changes are debounced to prevent excessive updates
   - Nutritional values are recalculated when quantities change

4. **Data Persistence**
   - Changes are saved either manually via save button or automatically with live edit
   - The system transforms the internal drag-drop state back to the API's expected format

5. **Real-time Updates**
   - The form listens for new ingredients or meals created elsewhere in the app
   - New items are automatically added to the appropriate stores

## User Experience Features

The MealGen drag and drop system includes several advanced UX features:

1. **Visual Transitions** - Smooth animations for item movements and hover states
   ```tsx
   sx={{
     opacity: isDragging ? 0.5 : 1,
     transform: isDragging ? "scale(1.05)" : "scale(1)",
     transition: "all 0.3s ease",
     // ...
   }}
   ```

2. **Glassmorphism Effects** - Modern blurred transparency for depth
   ```tsx
   sx={{
     backgroundColor: alpha(theme.palette.background.paper, 0.8),
     backdropFilter: "blur(8px)",
     // ...
   }}
   ```

3. **Color-Coded Types** - Visual differentiation between ingredients and meals
   ```tsx
   border: isIngredient
     ? `1px solid ${alpha(theme.palette.success.main, 0.4)}`
     : `1px solid ${alpha(theme.palette.secondary.main, 0.4)}`,
   ```

4. **Instant Feedback** - Nutritional calculations update in real-time
   ```tsx
   // Effect to recalculate nutrition when relevant state changes
   useEffect(() => {
     if (initialized) {
       calculateTotalNutrition();
     }
   }, [items, itemQuantities, mealPlanOrder, ingredients, meals, initialized]);
   ```

5. **Live Edit Mode** - Automatic saving of changes as they're made
   ```tsx
   // Toggle for live edit mode
   <FormControlLabel
     control={
       <Switch
         checked={liveEditMode}
         onChange={(e) => setLiveEditMode(e.target.checked)}
         // ...
       />
     }
     label="Live Edit"
   />
   ```

> [!NOTE]
> The drag and drop system was one of the last things finished for the project deadline. \
> This is because bugs were common, hard to catch, and harder to solve. \
> I had to refactor the code multiple times to get it to work as intended and still be performant.

## Group Management

A unique feature of MealGen's drag and drop system is the ability to create, rename, and delete custom groups:

1. **Creating Groups**
   ```tsx
   // Add a new meal plan group
   const addNewGroup = () => {
     const groupId = `group-${Date.now()}`;
     
     // Add empty list to items state
     setItems((prev) => ({
       ...prev,
       [groupId]: [],
     }));
     
     // Add new column data
     setColumns((prev) => ({
       ...prev,
       [groupId]: {
         id: groupId,
         title: "New Group",
         type: "meal-plan",
         isFixed: false,
       },
     }));
     
     // Add to meal plan order
     setMealPlanOrder((prev) => [...prev, groupId]);
   };
   ```

2. **Renaming Groups**
   - Inline editing with toggle between view and edit modes
   - Save on Enter or click, cancel on Escape

3. **Deleting Groups**
   - Returns items to their original stores
   - Removes group from the column list and order

## Nutritional Tracking

The system provides comprehensive nutritional tracking:

1. **Per-Item Calculation** - Each item displays its own nutritional data
2. **Group Totals** - Each meal plan group shows calorie totals in its header
3. **Overall Summary** - A nutrition tracker component displays totals for the entire meal plan

```tsx
// Calculate total nutrition for a group
const calculateGroupNutrition = (groupId: string) => {
  return (
    items[groupId]?.reduce(
      (total, itemId) => {
        const item = itemsData[itemId];
        const quantity = itemQuantities[itemId] || 1;

        if (item) {
          return {
            calories: total.calories + (item.macros?.calories || 0) * quantity,
            protein: total.protein + (item.macros?.protein || 0) * quantity,
            carbs: total.carbs + (item.macros?.carbs || 0) * quantity,
            fat: total.fat + (item.macros?.fat || 0) * quantity,
          };
        }
        return total;
      },
      { calories: 0, protein: 0, carbs: 0, fat: 0 },
    ) || { calories: 0, protein: 0, carbs: 0, fat: 0 }
  );
};
```

> [!NOTE]
> Nutrition calculation is only done during certain events to avoid performance issues.

## Integration with Real-time Updates

The drag and drop system integrates with the application's real-time update system:

1. **Websocket Subscriptions** - The application listens for changes to ingredients and meals
2. **Dynamic Updates** - When new items are added elsewhere, they appear in the relevant stores
3. **Auto-synchronization** - Live edit mode sends changes to other connected clients

## Key Takeaways

The drag and drop system in MealGen demonstrates several important concepts in modern web development:

1. **Advanced React Patterns** - Using hooks, callbacks, and effects for complex UIs
2. **Custom Drag and Drop Implementation** - Building on top of DnD Kit for a domain-specific solution
3. **Performance Optimization** - Using memoization and debouncing to maintain responsiveness
4. **Complex State Management** - Managing multiple interrelated state objects
5. **Modern UI Design** - Implementing glassmorphism and subtle animations for a premium feel
6. **Real-time Collaboration** - Enabling multi-user editing with automatic synchronization

This implementation showcases how a complex, interactive UI can be built with React while maintaining performance, usability, and visual appeal. The system provides an intuitive interface that simplifies the complex task of meal planning while providing immediate feedback on nutritional content.
