# Type Alias vs Interface in TypeScript: কোনটি কখন ব্যবহার করব?

## Introduction

TypeScript-এ `type` alias এবং `interface`—দুটোই data-এর structure define করতে ব্যবহার হয়। শুরুতে এদের একই রকম মনে হতে পারে, কারণ দুটো দিয়েই object-এর property ও তার type নির্ধারণ করা যায়। তবে real project-এ কাজ করার সময় কিছু গুরুত্বপূর্ণ difference জানা দরকার।

## Detailed Explanation with Code Examples

ধরুন, একটি application-এ user-এর information রাখতে হবে। এখানে `interface` ব্যবহার করে object structure define করতে পারি:

```ts
interface User {
  id: number;
  name: string;
}

interface Admin extends User {
  role: string;
}

const admin: Admin = {
  id: 1,
  name: "Rahim",
  role: "manager"
};
```

এখানে `Admin` interface, `User`-এর property inherit করেছে। Interface-এর একটি useful feature হলো declaration merging—একই নামে আবার interface declare করলে TypeScript তার property-গুলো merge করতে পারে।

অন্যদিকে, `type` alias আরও flexible। এটি object ছাড়াও union, tuple, primitive alias এবং intersection define করতে পারে।

```ts
type Status = "pending" | "success" | "failed";

type Product = {
  name: string;
  price: number;
};

type FeaturedProduct = Product & {
  discount: number;
};
```

এখানে `Status` শুধু নির্দিষ্ট তিনটি value accept করবে। আবার `FeaturedProduct`-এ `Product`-এর property-এর সঙ্গে `discount` যোগ হয়েছে।

তাহলে কোনটি choose করবেন? Object structure বা class-এর contract define করতে `interface` ভালো choice। আর union, tuple বা complex type combine করতে `type` বেশি convenient। মনে রাখবেন, দুটো দিয়েই object shape define করা যায়।

## Conclusion

`type` এবং `interface`—কোনোটিই সব ক্ষেত্রে best নয়। Project-এর requirement বুঝে ব্যবহার করাই smart approach। Consistent থাকলে code readable এবং maintainable হবে।