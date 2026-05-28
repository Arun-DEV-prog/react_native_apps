# react_native_apps

# 📱 MacroZone - Macro Tracking Fitness App

A React Native fitness app built with **Expo 56** that helps users log meals and track daily macronutrient intake (calories, protein, carbs, and fat).

## 🎯 Project Overview

**MacroZone** is a macro-tracking app with three main features:

- **Home Dashboard** - View today's macro totals vs daily goals
- **Add Meal** - Log new meals with nutritional information
- **All Meals** - View all meals logged for today with delete functionality

---

## 🏗️ Architecture & Tech Stack

- **Framework**: Expo 56 (React Native for iOS, Android, Web)
- **Language**: TypeScript
- **State Management**: React Context API
- **Navigation**: Expo Router (file-based routing)
- **UI Components**: React Native, Ionicons
- **Styling**: React Native StyleSheet

---

## 📂 Project Structure

```
src/
├── app/                         # Navigation & screens
│   ├── _layout.tsx             # Root layout wrapper
│   └── (tabs)/                 # Tab-based navigation
│       ├── _layout.tsx         # Tab configuration
│       ├── index.tsx           # Home screen
│       ├── add-meal.tsx        # Add meal screen
│       └── meal.tsx            # View all meals screen
├── components/                 # Reusable UI components
│   ├── MacroCard.tsx           # Single macro display card
│   ├── MacroGrid.tsx           # 2x2 grid of macro cards
│   ├── MealInput.tsx           # Add meal form
│   ├── MealItem.tsx            # Individual meal list item
│   └── HomeHeader.tsx          # Date display header
├── contexts/                   # React Context (state management)
│   └── MealsContext.tsx        # Global meals state
├── hooks/                      # Custom React hooks
└── styles/                     # Global styles & theme
    └── global.ts               # Color theme & global styles
```

---

## 🚀 Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the app

```bash
npx expo start
```

### 3. Run on device/emulator

```bash
npm run android    # Android emulator
npm run ios        # iOS simulator
npm run web        # Web browser
```

---

## 💻 Code Explanations

### 1️⃣ Root Layout - `src/app/_layout.tsx`

Entry point of the app. Wraps all screens with the MealsProvider.

```typescript
import { MealsProvider } from "@/contexts/MealsContext";
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    // MealsProvider wraps entire app - makes meal data available everywhere
    <MealsProvider>
      {/* Stack: navigation system (like a stack of screens) */}
      <Stack screenOptions={{ headerShown: false }}>
        {/* Renders (tabs) folder - all tabbed screens */}
        <Stack.Screen name="(tabs)" />
      </Stack>
    </MealsProvider>
  );
}
```

**Key Points:**

- `<MealsProvider>` - Provides global state to all child components
- `<Stack>` - Navigation container for managing screen transitions
- `headerShown: false` - Hides default header (custom UI instead)

---

### 2️⃣ State Management - `src/contexts/MealsContext.tsx`

Manages all meal data using React Context API.

```typescript
// DEFINE DATA STRUCTURE
export interface Meal {
  id: string;              // Unique ID: "1716865432123"
  name: string;            // "Chicken & Rice"
  calories: number;        // 600
  protein: number;         // 45
  carbs: number;           // 70
  fat: number;             // 12
  timestamp: Date;         // May 28, 2026, 2:30 PM
}

// DEFINE CONTEXT TYPE
interface MealsContextType {
  meals: Meal[];           // Array of all meals
  addMeal: (meal: Omit<Meal, "id" | "timestamp">) => void;
  deleteMeal: (id: string) => void;
  getTodaysMacros: () => { ... };  // Calculate daily totals
}

// CREATE PROVIDER COMPONENT
export function MealsProvider({ children }: { children: ReactNode }) {
  const [meals, setMeals] = useState<Meal[]>([]);

  // ADD MEAL: Generate ID & timestamp, add to array
  const addMeal = (meal: Omit<Meal, "id" | "timestamp">) => {
    const newMeal: Meal = {
      ...meal,
      id: Date.now().toString(),  // Unique ID from current time
      timestamp: new Date(),       // Current date/time
    };
    setMeals([...meals, newMeal]);
  };

  // DELETE MEAL: Remove by ID
  const deleteMeal = (id: string) => {
    setMeals(meals.filter((meal) => meal.id !== id));
  };

  // GET TODAY'S TOTALS: Sum all macros for today's meals
  const getTodaysMacros = () => {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    const todaysMeals = meals.filter((meal) => {
      const mealDate = new Date(meal.timestamp);
      mealDate.setHours(0, 0, 0, 0);
      return mealDate.getTime() === today.getTime();
    });

    return todaysMeals.reduce(
      (acc, meal) => ({
        calories: acc.calories + meal.calories,
        protein: acc.protein + meal.protein,
        carbs: acc.carbs + meal.carbs,
        fat: acc.fat + meal.fat,
      }),
      { calories: 0, protein: 0, carbs: 0, fat: 0 }
    );
  };

  return (
    <MealsContext.Provider
      value={{ meals, addMeal, deleteMeal, getTodaysMacros }}
    >
      {children}
    </MealsContext.Provider>
  );
}

// CUSTOM HOOK: Easy way to use context
export function useMeals() {
  const context = useContext(MealsContext);
  if (context === undefined) {
    throw new Error("useMeals must be used within a MealsProvider");
  }
  return context;
}
```

**Usage Example:**

```typescript
const { meals, addMeal, getTodaysMacros } = useMeals();

addMeal({
  name: "Breakfast",
  calories: 500,
  protein: 30,
  carbs: 50,
  fat: 15,
});

const totals = getTodaysMacros();
// Returns: { calories: 500, protein: 30, carbs: 50, fat: 15 }
```

---

### 3️⃣ Tab Navigation - `src/app/(tabs)/_layout.tsx`

Creates a 3-tab bottom navigation interface.

```typescript
import { Tabs } from "expo-router";
import { Ionicons } from "@expo/vector-icons";
import { colors } from "@/styles/global";

export default function TabLayout() {
  return (
    <Tabs
      screenOptions={{
        headerShown: false,
        tabBarStyle: {
          backgroundColor: colors.background,
          borderTopColor: colors.surface,
        },
        tabBarActiveTintColor: colors.primary,    // Cyan when selected
        tabBarInactiveTintColor: colors.textSecondary,  // Gray when not
      }}
    >
      {/* TAB 1: HOME */}
      <Tabs.Screen
        name="index"
        options={{
          title: "Home",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home" size={size} color={color} />
          ),
        }}
      />

      {/* TAB 2: ADD MEAL */}
      <Tabs.Screen
        name="add-meal"
        options={{
          title: "Add Meal",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="add-circle" size={size} color={color} />
          ),
        }}
      />

      {/* TAB 3: ALL MEALS */}
      <Tabs.Screen
        name="meal"
        options={{
          title: "All Meals",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="list" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

---

### 4️⃣ Home Screen - `src/app/(tabs)/index.tsx`

Displays dashboard with today's macro totals.

```typescript
import { useMeals } from "@/contexts/MealsContext";
import { useEffect, useState } from "react";
import { Text, View } from "react-native";
import HomeHeader from "@/components/HomeHeader";
import MacroGrid from "@/components/MacroGrid";
import { globalStyles } from "@/styles/global";

export default function HomeScreen() {
  const { getTodaysMacros } = useMeals();

  const [macros, setMacros] = useState({
    calories: 0,
    protein: 0,
    carbs: 0,
    fat: 0,
  });

  // Update macros when component loads
  useEffect(() => {
    setMacros(getTodaysMacros());
  }, [getTodaysMacros]);

  return (
    <View style={globalStyles.container}>
      <Text style={globalStyles.title}>MacroZone</Text>
      <HomeHeader />  {/* Displays current date */}
      <MacroGrid macros={macros} />  {/* 2x2 grid of macro cards */}
    </View>
  );
}
```

**Flow:**

1. Load component
2. Call `getTodaysMacros()` to calculate daily totals
3. Store result in state
4. Pass to MacroGrid for display

---

### 5️⃣ Add Meal Form - `src/components/MealInput.tsx`

Form component for logging new meals.

```typescript
import { useMeals } from "@/contexts/MealsContext";
import { useState } from "react";
import { Alert, TextInput, TouchableOpacity, View } from "react-native";

interface MealInputProps {
  onMealAdded?: () => void;  // Callback after meal added
}

export default function MealInput({ onMealAdded }: MealInputProps) {
  const { addMeal } = useMeals();

  // STATE: Form input values
  const [name, setName] = useState("");
  const [calories, setCalories] = useState("");
  const [protein, setProtein] = useState("");
  const [carbs, setCarbs] = useState("");
  const [fat, setFat] = useState("");

  // HANDLE SUBMIT
  const handleAddMeal = () => {
    // Validate meal name
    if (!name.trim()) {
      Alert.alert("Error", "Please enter a meal name");
      return;
    }

    // Validate all macros are filled
    if (!calories || !protein || !carbs || !fat) {
      Alert.alert("Error", "Please fill in all macro values");
      return;
    }

    // ADD MEAL TO CONTEXT
    addMeal({
      name: name.trim(),
      calories: parseFloat(calories),  // Convert string to number
      protein: parseFloat(protein),
      carbs: parseFloat(carbs),
      fat: parseFloat(fat),
    });

    // CLEAR FORM
    setName("");
    setCalories("");
    setProtein("");
    setCarbs("");
    setFat("");

    // SHOW SUCCESS
    Alert.alert("Success", "Meal added successfully");
    onMealAdded?.();  // Navigate back to home
  };

  return (
    <View>
      <TextInput
        placeholder="Meal name (e.g., Chicken & Rice)"
        value={name}
        onChangeText={setName}
      />

      {/* Calories & Protein row */}
      <View style={{ flexDirection: "row" }}>
        <TextInput placeholder="Calories" keyboardType="decimal-pad" value={calories} onChangeText={setCalories} />
        <TextInput placeholder="Protein (g)" keyboardType="decimal-pad" value={protein} onChangeText={setProtein} />
      </View>

      {/* Carbs & Fat row */}
      <View style={{ flexDirection: "row" }}>
        <TextInput placeholder="Carbs (g)" keyboardType="decimal-pad" value={carbs} onChangeText={setCarbs} />
        <TextInput placeholder="Fat (g)" keyboardType="decimal-pad" value={fat} onChangeText={setFat} />
      </View>

      <TouchableOpacity onPress={handleAddMeal}>
        <Text>Add Meal</Text>
      </TouchableOpacity>
    </View>
  );
}
```

---

### 6️⃣ Macro Card - `src/components/MacroCard.tsx`

Displays a single macro value (calories, protein, carbs, or fat).

```typescript
import { StyleSheet, Text, View } from "react-native";

type MacroCardProps = {
  label: string;      // "Protein"
  value: string;      // "45"
  goal: string;       // "150g"
  color: string;      // "#4ecdc4"
  unit?: string;      // "g"
};

export default function MacroCard({
  label,
  value,
  goal,
  color,
  unit = "",
}: MacroCardProps) {
  return (
    <View style={[styles.card, { borderLeftColor: color }]}>
      <Text style={styles.label}>{label}</Text>
      <Text style={styles.value}>{value}{unit}</Text>
      <Text style={styles.goal}>/ {goal}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: "#16213e",
    borderRadius: 12,
    padding: 16,
    width: "47%",
    borderLeftWidth: 4,  // Colored left border
  },
  label: {
    fontSize: 14,
    color: "#a0a0b0",
  },
  value: {
    fontSize: 28,
    fontWeight: "bold",
    color: "#ffffff",
    marginTop: 4,
  },
  goal: {
    fontSize: 14,
    color: "#a0a0b0",
    marginTop: 2,
  },
});
```

**Card Layout:**

```
╔════════════════════╗
║ Protein            │  ← label
║ 45g                │  ← value
║ / 150g             │  ← goal
╚════════════════════╝
 ◄ colored border
```

---

### 7️⃣ Macro Grid - `src/components/MacroGrid.tsx`

Arranges 4 MacroCards in a 2×2 grid.

```typescript
import { StyleSheet, View } from "react-native";
import MacroCard from "./MacroCard";

interface MacroGridProps {
  macros?: {
    calories: number;
    protein: number;
    carbs: number;
    fat: number;
  };
}

export default function MacroGrid({
  macros = { calories: 0, protein: 0, carbs: 0, fat: 0 },
}: MacroGridProps) {
  return (
    <View style={styles.grid}>
      <MacroCard
        label="Calories"
        value={macros.calories.toFixed(0)}
        goal="2,000"
        color="#ff6b6b"
      />
      <MacroCard
        label="Protein"
        value={macros.protein.toFixed(1)}
        goal="150g"
        color="#4ecdc4"
        unit="g"
      />
      <MacroCard
        label="Carbs"
        value={macros.carbs.toFixed(1)}
        goal="250g"
        color="#ffd93d"
        unit="g"
      />
      <MacroCard
        label="Fat"
        value={macros.fat.toFixed(1)}
        goal="65g"
        color="#6bcb77"
        unit="g"
      />
    </View>
  );
}

const styles = StyleSheet.create({
  grid: {
    flexDirection: "row",
    flexWrap: "wrap",
    gap: 12,
  },
});
```

---

### 8️⃣ Meal Item - `src/components/MealItem.tsx`

Displays a single meal in the meals list with delete button.

```typescript
import { Meal } from "@/contexts/MealsContext";
import { colors } from "@/styles/global";
import { Ionicons } from "@expo/vector-icons";
import { StyleSheet, Text, TouchableOpacity, View } from "react-native";

interface MealItemProps {
  meal: Meal;
  onDelete: (id: string) => void;
}

export default function MealItem({ meal, onDelete }: MealItemProps) {
  // Format time: "2:30 PM"
  const mealTime = new Date(meal.timestamp).toLocaleTimeString("en-US", {
    hour: "2-digit",
    minute: "2-digit",
  });

  return (
    <View style={styles.card}>
      {/* HEADER: NAME + TIME + DELETE */}
      <View style={styles.header}>
        <View style={styles.titleSection}>
          <Text style={styles.mealName}>{meal.name}</Text>
          <Text style={styles.time}>{mealTime}</Text>
        </View>

        {/* DELETE BUTTON */}
        <TouchableOpacity onPress={() => onDelete(meal.id)}>
          <Ionicons name="trash" size={20} color={colors.alert} />
        </TouchableOpacity>
      </View>

      {/* MACROS IN A ROW */}
      <View style={styles.macrosGrid}>
        <View style={styles.macroItem}>
          <Text style={styles.macroLabel}>Calories</Text>
          <Text style={styles.macroValue}>{meal.calories}</Text>
        </View>
        <View style={styles.macroItem}>
          <Text style={styles.macroLabel}>Protein</Text>
          <Text style={styles.macroValue}>{meal.protein}g</Text>
        </View>
        <View style={styles.macroItem}>
          <Text style={styles.macroLabel}>Carbs</Text>
          <Text style={styles.macroValue}>{meal.carbs}g</Text>
        </View>
        <View style={styles.macroItem}>
          <Text style={styles.macroLabel}>Fat</Text>
          <Text style={styles.macroValue}>{meal.fat}g</Text>
        </View>
      </View>
    </View>
  );
}
```

**Meal Card Layout:**

```
┌─────────────────────────────────┐
│ Chicken Rice        2:30 PM  🗑️  │
├─────────────────────────────────┤
│ Calories  │ Protein │ Carbs │ Fat │
│   600     │  45g    │ 70g   │ 12g │
└─────────────────────────────────┘
```

---

### 9️⃣ All Meals Screen - `src/app/(tabs)/meal.tsx`

Shows all meals logged for today.

```typescript
import { useMeals } from "@/contexts/MealsContext";
import { useEffect, useState } from "react";
import { ScrollView, StyleSheet, Text, View } from "react-native";
import MealItem from "@/components/MealItem";
import { colors, globalStyles } from "@/styles/global";

export default function MealsScreen() {
  const { meals, deleteMeal } = useMeals();
  const [refresh, setRefresh] = useState(0);

  useEffect(() => {
    setRefresh((prev) => prev + 1);
  }, [meals]);

  // FILTER: ONLY TODAY'S MEALS
  const todaysMeals = meals.filter((meal) => {
    const today = new Date();
    const mealDate = new Date(meal.timestamp);
    return (
      today.getFullYear() === mealDate.getFullYear() &&
      today.getMonth() === mealDate.getMonth() &&
      today.getDate() === mealDate.getDate()
    );
  });

  return (
    <ScrollView style={globalStyles.container}>
      <Text style={globalStyles.title}>Today's Meals</Text>

      {/* EMPTY STATE */}
      {todaysMeals.length === 0 ? (
        <View style={styles.emptyContainer}>
          <Text style={styles.emptyText}>No meals logged today</Text>
          <Text style={styles.emptySubtext}>Add a meal to get started</Text>
        </View>
      ) : (
        <View>
          <Text style={globalStyles.sectionTitle}>
            Total: {todaysMeals.length} meals
          </Text>
          {todaysMeals.map((meal) => (
            <MealItem
              key={meal.id}
              meal={meal}
              onDelete={deleteMeal}
            />
          ))}
        </View>
      )}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  emptyContainer: {
    alignItems: "center",
    justifyContent: "center",
    paddingVertical: 60,
  },
  emptyText: {
    fontSize: 18,
    color: colors.textSecondary,
    marginBottom: 8,
  },
  emptySubtext: {
    fontSize: 14,
    color: colors.textSecondary,
    opacity: 0.7,
  },
});
```

---

### 🔟 Global Styles - `src/styles/global.ts`

Centralized color theme and reusable styles.

```typescript
import { StyleSheet } from "react-native";

// DARK THEME COLOR PALETTE
export const colors = {
  background: "#1a1a2e", // Main background (dark navy)
  header: "#242444", // Header background
  surface: "#2a2a4a", // Cards/surfaces (lighter navy)
  primary: "#4fc3f7", // Accent color (cyan)
  text: "#ffffff", // Main text (white)
  textSecondary: "#a0a0b0", // Secondary text (gray)
  alert: "#ff5252", // Error/alert (red)
};

// REUSABLE GLOBAL STYLES
export const globalStyles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
    paddingTop: 60,
    paddingHorizontal: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: "bold",
    color: colors.text,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: "600",
    color: colors.textSecondary,
    marginTop: 30,
    marginBottom: 16,
  },
  header: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
  },
});
```

---

## 📊 Data Flow

```
┌──────────────────────────────────────────┐
│   Root Layout (_layout.tsx)              │
│   ├─ MealsProvider (Context Wrapper)     │
│   │  └─ Provides: meals, addMeal, etc.   │
└──────────────────────────────────────────┘
              │
              ├─ Home Tab (index.tsx)
              │  └─ Displays MacroGrid with today's totals
              │
              ├─ Add Meal Tab (add-meal.tsx)
              │  └─ Form to add new meals
              │
              └─ All Meals Tab (meal.tsx)
                 └─ List of meals with delete options
```

---

## 🎨 Color Theme

| Element          | Color        | Hex     |
| ---------------- | ------------ | ------- |
| Background       | Dark Navy    | #1a1a2e |
| Surface          | Lighter Navy | #2a2a4a |
| Primary (Accent) | Cyan         | #4fc3f7 |
| Text             | White        | #ffffff |
| Secondary Text   | Gray         | #a0a0b0 |
| Alert            | Red          | #ff5252 |

---

## 📦 Dependencies

- **expo** ~56.0.5 - Framework
- **react-native** 0.85.3 - UI layer
- **expo-router** ~56.2.7 - Navigation
- **@expo/vector-icons** ^15.1.1 - Icons
- **react** 19.2.3 - UI library
- **typescript** ~6.0.3 - Type safety

---

## 🧩 Development Features

- **File-based routing** with Expo Router
- **TypeScript** for type safety
- **React Context API** for state management
- **Responsive design** for mobile/tablet/web
- **Dark theme** UI
- **Date filtering** for daily meal tracking
- **Real-time updates** when meals are added/deleted

---

## 📚 Learn More

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Docs](https://reactnative.dev/)
- [Expo Router Guide](https://docs.expo.dev/router/introduction/)
- [TypeScript in React Native](https://docs.expo.dev/guides/typescript/)

---

## 📝 License

MIT

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
