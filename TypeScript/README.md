# TypeScript

This directory contains solutions for the TypeScript project covering static types, interfaces, classes, DOM manipulation, generics, namespaces, declaration merging, ambient declarations, and nominal typing.

## Repeated Configuration & Core Files

Most task folders reuse the same baseline configuration files alongside their source files:

* **`package.json`**: Defines project scripts (`start-dev`, `build`, `test`) and development dependencies for TypeScript, Webpack, Jest, and ESLint.
* **`tsconfig.json`**: Configures TypeScript compiler options (`strict: true`, `noImplicitAny: true`, target/module settings, source maps, and `DOM` + `ES2020` libraries).
* **`webpack.config.js`**: Configures Webpack bundling with `ts-loader`, `ForkTsCheckerWebpackPlugin` for type checking, `CleanWebpackPlugin`, and `HtmlWebpackPlugin`.
* **`.eslintrc.js`** *(used in `task_0`)*: Configures ESLint with `@typescript-eslint/parser` and `@typescript-eslint/recommended` rules linked to `tsconfig.json`.
* **`js/main.ts`**: The primary TypeScript entry file in `task_0`, `task_1`, `task_2`, `task_3`, and `task_5`.

## Tasks Overview

| Task | Folder & File(s) | Description |
| :--- | :--- | :--- |
| **Task 0: Creating an interface for a student** | `task_0/js/main.ts` | Defines the `Student` interface (`firstName`, `lastName`, `age`, `location`), stores `student1` and `student2` in `studentsList`, and renders a table displaying each student's `firstName` and `location`. |
| **Task 1: Let's build a Teacher interface** | `task_1/js/main.ts` | Defines `Teacher` with `readonly` `firstName` and `lastName`, required `fullTimeEmployee` and `location`, optional `yearsOfExperience`, and an index signature for extra properties. |
| **Task 2: Extending the Teacher class** | `task_1/js/main.ts` | Defines `Directors` extending `Teacher` with a required numeric `numberOfReports` attribute. |
| **Task 3: Printing teachers** | `task_1/js/main.ts` | Defines `printTeacherFunction` and implements `printTeacher(firstName, lastName)` to return `<first initial>. <lastName>`. |
| **Task 4: Writing a class** | `task_1/js/main.ts` | Defines `StudentConstructor` and `StudentClassInterface`, and implements `StudentClass` with `workOnHomework()` and `displayName()`. |
| **Task 5: Advanced types Part 1** | `task_2/js/main.ts` | Defines `DirectorInterface` and `TeacherInterface`, implements `Director` and `Teacher` classes, and implements `createEmployee` based on `salary`. |
| **Task 6: Creating functions specific to employees** | `task_2/js/main.ts` | Implements the `isDirector` type predicate and `executeWork` to run `workDirectorTasks()` or `workTeacherTasks()`. |
| **Task 7: String literal types** | `task_2/js/main.ts` | Defines the `Subjects` string literal type (`'Math' \| 'History'`) and implements `teachClass` to return the corresponding teaching message. |
| **Task 8: Ambient Namespaces** | `task_3/js/interface.ts`, `task_3/js/crud.d.ts`, `task_3/js/crud.js`, `task_3/js/main.ts` | Defines `RowID` and `RowElement`, declares ambient types for `crud.js` in `crud.d.ts`, and uses them in `main.ts` with a triple-slash reference. |
| **Task 9: Namespace & Declaration merging** | `task_4/js/subjects/Teacher.ts`, `Subject.ts`, `Cpp.ts`, `React.ts`, `Java.ts` | Groups `Teacher`, `Subject`, `Cpp`, `React`, and `Java` under the `Subjects` namespace and merges optional teaching experience fields into `Teacher`. |
| **Task 10: Brand convention & Nominal typing** | `task_5/js/main.ts` | Defines `MajorCredits` and `MinorCredits` with brand fields and implements `sumMajorCredits` and `sumMinorCredits`. |