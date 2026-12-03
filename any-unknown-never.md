
# How does TypeScript's type hierarchy work with any, unknown, and never? Why is unknown always preferred over any?

## Introduction

TypeScript-এ any, unknown এবং never তিনটি গুরুত্বপূর্ণ Type। এগুলো বিভিন্ন ধরনের Data Handle করতে সাহায্য করে। 

## Detailed Explanation

### 1. Any Type
any ব্যবহার করলে TypeScript কোনো নির্দিষ্ট Data Type Check করে না। একটি Variable এ যেকোনো ধরনের Value রাখা যায়।

**Example:**

```ts
let data: any = "Hello";

data = 100;
data = true;
```

এখানে String, Number এবং Boolean সব ধরনের Value রাখা সম্ভব। কিন্তু ভুল Data ব্যবহার করলেও TypeScript Error দেখায় না।

### 2. Unknown Type

unknown ও যেকোনো ধরনের Data গ্রহণ করতে পারে। কিন্তু ব্যবহার করার আগে Data Type Check করতে হয়।

**Example:**

```ts
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

এখানে প্রথমে Check করা হয়েছে Value String কি না। তারপর toUpperCase() ব্যবহার করা হয়েছে। ফলে ভুল হওয়ার সম্ভাবনা কমে যায়।

### 3. Never Type

never এমন একটি Type যেখানে কোনো Value Assign করা যায় না। সাধারণত কোনো Function সবসময় Error Throw করলে never ব্যবহার করা হয়।

**Example:**

```ts
function showError(message: string): never {
  throw new Error(message);
}
```

এই Function কখনো স্বাভাবিকভাবে কোনো Value Return করে না। কারণ এটি সবসময় Error তৈরি করে।

### 4. Why Is Unknown Better Than Any?

unknown ব্যবহার করলে Data ব্যবহারের আগে Type Check করতে হয়। ফলে অনেক ভুল সহজে ধরা যায়। কিন্তু any ব্যবহার করলে TypeScript এ Type Checking এড়িয়ে যাওয়া হয়। তাই নিরাপদ Code লেখার জন্য unknown বেশি ভালো।

**Example:**

```ts
let myData: unknown = "Hello";

// Type checking before use
if (typeof myData === "string") {
  console.log(myData.toUpperCase());
}
```

এখানে Type Check করার পর String এর Method ব্যবহার করা হয়েছে।

## Conclusion

any, unknown এবং never TypeScript এ গুরুত্বপূর্ণ Type। যেকোনো Data গ্রহণ করতে any বা unknown ব্যবহার করা যায়। তবে নিরাপত্তার জন্য unknown বেশি ভালো। আর যে Function স্বাভাবিকভাবে Return করে না, সেখানে never ব্যবহার করা হয়। 
