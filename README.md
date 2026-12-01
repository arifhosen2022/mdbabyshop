# Mohammad Baby Shop

বাংলা বেবি-প্রোডাক্ট অনলাইন স্টোর — WhatsApp checkout সহ।

## বর্তমান ফিচার
- মোবাইল ও ডেস্কটপ উপযোগী বাংলা storefront
- ক্যাটাগরি ও পণ্য সার্চ
- পণ্যের quantity control ও shopping cart
- ঢাকা ডেলিভারি ৳৬৫, ঢাকার বাইরে ৳১১৫
- পণ্যের মোট মূল্য ৳১,৫০০ বা বেশি হলে ফ্রি ডেলিভারি
- WhatsApp অর্ডার: 01825-185299
- Custom domain: mdbabyshop.xyz

## পণ্য যোগ করা
`products.js` ফাইলে যাচাইকৃত পণ্যের নাম, ক্যাটাগরি, দাম ও ছবি যোগ করুন। ছবিগুলো `assets/` ফোল্ডারে রাখুন। উদাহরণ:
```js
window.PRODUCTS = [
  {id: 1, name: "বেবি ফিডিং সেট", category: "ফিডিং", price: 250, image: "assets/product-1.jpg"}
];
```

**গুরুত্বপূর্ণ:** রেফারেন্স সাইটের সম্পূর্ণ যাচাইকৃত পণ্যের তালিকা/দাম/ছবি এখনো পাওয়া যায়নি; তাই ভুল তথ্য দিয়ে পণ্য দেখানো হয়নি। পণ্য যোগ করলে ক্যাটালগ দেখা যাবে।

## GitHub Pages
Repository Settings → Pages → Build and deployment → Source: **GitHub Actions** নির্বাচন করুন। Workflow স্বয়ংক্রিয়ভাবে সাইট publish করবে। Custom domain হিসেবে `mdbabyshop.xyz` সেট করুন এবং DNS-এ apex domain-এর জন্য GitHub Pages-এর A records ও `www`-এর CNAME যোগ করুন।