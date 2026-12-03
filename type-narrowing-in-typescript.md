# Type Narrowing in TypeScript: typeof, instanceof এবং in Operator

## Introduction

ধরুন, একটি function কখনো `string`, আবার কখনো `number` value receive করতে পারে। TypeScript-এ একে union type দিয়ে লেখা যায়। কিন্তু value-টি আসলে কোন type-এর, সেটা check না করে সব operation করা সম্ভব নয়। এই problem solve করতেই Type Narrowing ব্যবহার করা হয়।

## Detailed Explanation with Code Examples

Type Narrowing হলো runtime check-এর মাধ্যমে কোনো variable-এর সম্ভাব্য type ছোট করে আনা। এতে TypeScript বুঝতে পারে নির্দিষ্ট condition-এর ভেতরে কোন operation safe।

**1. typeof operator**

Primitive type যেমন `string` বা `number` check করতে `typeof` ব্যবহার হয়।

```ts
function showValue(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}
```

এখানে value string হলে uppercase হবে, আর number হলে দুই decimal place দেখাবে।

**2. instanceof operator**

কোনো object নির্দিষ্ট class-এর instance কি না, তা check করতে `instanceof` কাজে লাগে।

```ts
class Dog {
  bark() {
    return "Woof!";
  }
}

function makeSound(pet: Dog | Date) {
  if (pet instanceof Dog) {
    return pet.bark();
  }
  return pet.toDateString();
}
```

**3. in operator**

কোনো object-এর মধ্যে নির্দিষ্ট property আছে কি না, তা check করতে `in` ব্যবহার করা হয়।

```ts
type Admin = { name: string; permissions: string[] };
type Customer = { name: string; email: string };

function getInfo(person: Admin | Customer) {
  if ("permissions" in person) {
    return person.permissions.join(", ");
  }
  return person.email;
}
```

এখানে `permissions` property থাকলে TypeScript বুঝতে পারে person হলো `Admin`; না হলে এটি `Customer` হিসেবে narrow হয়।

## Conclusion

Type Narrowing code-কে safer এবং easier to maintain করে। Primitive value-এর জন্য `typeof`, class instance-এর জন্য `instanceof`, আর object property check করার জন্য `in` ব্যবহার করুন। এতে unnecessary type assertion কমে এবং ভুল operation করার chance-ও কমে।