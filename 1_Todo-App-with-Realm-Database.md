# React Native Todo App with Realm Database

This tutorial guides you through creating a Todo application in React Native using Realm for local data persistence.

## 1. Install Dependencies

Install Realm and the React Native bindings:

```bash
npm install realm @realm/react
# or
yarn add realm @realm/react
```

**iOS Pod Installation:**
Don't forget to install pods for iOS:
```bash
cd ios && pod install && cd ..
```

## 2. Define Realm Schema

Create a model to represent your Tasks. Create a file named `Task.ts` (or `Task.js`).

**Challenge:** Define a `Task` class that extends `Realm.Object`. It should have an `_id` (primary key), `description`, `isComplete`, and `createdAt`.

```typescript
// Task.ts
import Realm, { BSON } from 'realm';

// TODO: Export a class named 'Task' extending Realm.Object
export class Task extends Realm.Object<Task> {
  // TODO: Define properties types
  // _id!: BSON.ObjectId;
  // description!: string;
  // ...

  static schema: Realm.ObjectSchema = {
    name: 'Task',
    // TODO: Define the primary key
    properties: {
      // TODO: Define schema properties for _id, description, isComplete, createdAt
      // _id: { type: 'objectId', default: () => new BSON.ObjectId() },
      // ...
    },
  };
}
```

## 3. Setup Realm Context

Configure the Realm Provider. Create a file `RealmContext.ts`.

**Challenge:** Use `createRealmContext` to create the provider and hooks.

```typescript
// RealmContext.ts
import { createRealmContext } from '@realm/react';
import { Task } from './Task';

// TODO: Create and export the Realm context passing the Task schema
// export const RealmContext = ...
```

## 4. Create the App Component

Now, implement the UI and logic in `App.tsx`.


**Challenge 1: Setup the Component Structure**
Create a functional component named `TaskList`. Inside, you will need to:
1.  Get the `realm` instance using `useRealm()`.
2.  Query the `Task` objects using `useQuery(Task)`.
3.  Create a state variable for the new task input.

**Challenge 2: Implement Task Operations**
Implement the following functions inside your component:
-   `addTask()`: Should start a write transaction (`realm.write`) to create a new `Task` object with the description from your state.
-   `toggleTaskStatus(task)`: Should start a write transaction to toggle the `isComplete` property of the passed task.
-   `deleteTask(task)`: Should start a write transaction to delete the passed task object.

**Challenge 3: Build the UI**
Construct the user interface:
-   **Input Area**: A `TextInput` for the task description and a "Add" button.
-   **List Area**: A `FlatList` to display the tasks.
    -   Each item should show the description.
    -   Each item should have a visual indicator for completion (e.g., a checkbox or style change).
    -   Each item should have a "Delete" button.

**Challenge 4: Wrap with Provider**
Finally, in your main `App` component, wrap everything with the `RealmProvider`.

```tsx
// App.tsx
import React, { useState } from 'react';
import {
  SafeAreaView,
  View,
  Text,
  TextInput,
  FlatList,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';
import { RealmContext } from './RealmContext';
import { Task } from './Task';

// TODO: Destructure RealmProvider, useRealm, and useQuery from RealmContext

const TaskList = () => {
  // TODO: Implement Challenge 1: Get realm and query tasks
  
  // TODO: Implement Challenge 2: Create addTask, toggleTaskStatus, and deleteTask functions

  return (
    <View style={styles.container}>
      {/* TODO: Implement Challenge 3: Build the UI with TextInput and FlatList */}
    </View>
  );
};

export default function App() {
  return (
    // TODO: Implement Challenge 4: Wrap with RealmProvider
    <SafeAreaView style={{ flex: 1 }}>
      <View style={styles.header}>
        <Text style={styles.headerTitle}>Realm Todo</Text>
      </View>
      <TaskList />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  // TODO: Add your styles here
  container: { flex: 1, padding: 20, backgroundColor: '#f5f5f5' },
  header: { padding: 20, backgroundColor: '#fff', alignItems: 'center', borderBottomWidth: 1, borderBottomColor: '#eee' },
  headerTitle: { fontSize: 20, fontWeight: 'bold' },
});
```

## 5. Frequently Asked Questions (FAQ)

### Where is the database stored locally?
Realm creates a `.realm` file on the device's file system. The default location depends on the platform:

- **iOS**: The file is stored in the application's **Documents** directory. You can access this via iTunes file sharing if enabled, or by printing `Realm.defaultPath` in your debug console.
- **Android**: The file is stored in `/data/data/<package_name>/files/`. You can access this using Android Studio's **Device File Explorer**.

### How does Realm work?
Unlike SQLite, Realm is not a relational database. It is an **object database** built from the ground up for mobile devices.

- **Zero-Copy**: Realm uses memory mapping (mmap) to map the file directly into memory. It doesn't copy data into a separate memory buffer, which makes reading extremely fast.
- **Live Objects**: Realm objects are "live." If you modify an object in one place, all other references to that object are instantly updated because they all point to the same data on disk.
- **Lazy Loading**: Realm only loads data when you access the properties of an object, allowing you to query huge datasets without performance penalties.
