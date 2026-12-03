

# What are the core differences between type aliases and interface in TypeScript? When should you choose one over the other?

## Introduction

TypeScript-এ type এবং interface ব্যবহার করে নিজের মতো Custom Type তৈরি করা যায়। এগুলো আমাদের Code-এর Data Structure নির্ধারণ করতে সাহায্য করে। ফলে ভুল Data ব্যবহার করার সম্ভাবনা কমে যায়। দেখতে প্রায় একই রকম হলেও এদের কিছু পার্থক্য রয়েছে।

## Detailed Explanation

### 1. Type Alias

type ব্যবহার করে আমরা একটি Custom Type তৈরি করতে পারি। এটি Object, String, Number এবং Union Type-এর জন্য ব্যবহার করা যায়।

**Example:**

```ts
type Student = {
  name: string;
  age: number;
};

const student: Student = {
  name: "Rakib",
  age: 25
};
```

এখানে Student-এর নাম String এবং বয়স Number হতে হবে। অন্য Data দিলে TypeScript Error দেখাবে।

### 2. Interface

interface মূলত Object-এর Structure তৈরি করতে ব্যবহার করা হয়। এটি বলে দেয় একটি Object-এর মধ্যে কী কী Property থাকবে।

**Example:**

```ts
interface Teacher {
  name: string;
  subject: string;
}

const teacher: Teacher = {
  name: "Shafi",
  subject: "Machine Learning"
};
```

এখানে Teacher-এর দুটি Property নির্ধারণ করা হয়েছে। তাই Object তৈরি করার সময় দুটি Property-ই দিতে হবে।

### 3. Core Differences

Type Alias এবং Interface-এর মধ্যে কিছু গুরুত্বপূর্ণ পার্থক্য রয়েছে।

- type দিয়ে Union এবং Intersection তৈরি করা যায়।
- interface দিয়ে extends ব্যবহার করে অন্য Interface-এর Property নেওয়া যায়।
- Interface একই নামে একাধিকবার Declare করলে Property যুক্ত হতে পারে। একে Declaration Merging বলে।
- Type Alias একই নামে আবার Declare করা যায় না।

### 4. When Should You Choose One Over the Other?

কখন type এবং কখন interface ব্যবহার করব, তা কাজের ওপর নির্ভর করে।

- যখন কোনো Object-এর Structure তৈরি করতে হবে, তখন interface ব্যবহার করা ভালো।
- যখন Union (|) বা Intersection (&) Type তৈরি করতে হবে, তখন type ব্যবহার করা ভালো।
- ছোট বা সাধারণ Project-এ দুটোর যেকোনো একটি ব্যবহার করা যায়।

**Example:**

```ts
type Status = "success" | "error" | "loading";

interface User {
  name: string;
  age: number;
}
```

এখানে Status-এর জন্য type ব্যবহার করেছি, কারণ এটি Union Type। অন্যদিকে User-এর Object Structure তৈরি করার জন্য interface ব্যবহার করেছি।

### Conclusion

Type এবং Interface দুটোই TypeScript-এর গুরুত্বপূর্ণ Feature। Object-এর Structure তৈরি করতে Interface ব্যবহার করা ভালো। অন্যদিকে Union, Intersection এবং বিভিন্ন ধরনের Custom Type তৈরি করতে Type Alias ব্যবহার করা সুবিধাজনক। প্রয়োজন অনুযায়ী যেকোনো একটি ব্যবহার করা যায়।
