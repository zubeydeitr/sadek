# قالب سَكينة لمتجر Shopify

قالب Shopify Online Store 2.0 عربي واتجاه RTL، يضم ثلاثة موكابات ومنتجات جاهزة للاستيراد.

## تثبيت القالب

```bash
shopify theme push --store your-store.myshopify.com
```

## إنشاء المنتجات

1. ارفع ملفات `assets/mockup-*.svg` إلى **Content > Files** في لوحة Shopify.
2. انسخ روابط الملفات الناتجة مكان الروابط المؤقتة في عمود `Image Src` داخل `data/products.csv`.
3. من **Products > Import** ارفع ملف `data/products.csv`.
4. أنشئ مجموعة آلية أو يدوية وأضف المنتجات الثلاثة، ثم اخترها من إعداد قسم "المنتجات المميزة" في محرر القالب.

> Shopify لا يسمح بإنشاء منتجات فعلية من ملفات القالب وحدها؛ يلزم الاستيراد من لوحة المتجر أو استخدام Admin API بمفتاح وصول.
