# Studio Edit · Shebayan E-Commerce

A single-store commerce project by Robiul Islam, founder of **Shebayan technology**. Studio Edit follows a small lifestyle retailer from a shopper's first product choice to a staff member fulfilling the order.

[Open the storefront](https://shop.shebayantechnology.com/) · [Explore store operations](https://shop.shebayantechnology.com/admin) · [Mobile view](screens/store-390.jpg)

![Desktop storefront with the Studio Edit collection](screens/store-1440.jpg)

## Try a sale

1. Choose **Desk**, open **Field Notebook** and add one **A5** notebook to the bag.
2. Enter **Dhaka** for delivery and apply **STUDIO10**. The ৳590 notebook receives a ৳59 discount. Delivery adds ৳60, for a total of **৳591**.
3. Confirm the sample order. Open **Store administration** in the same browser to find the receipt and fulfilment controls.
4. Open the order to inspect the sample address. Cancel the pending order to return the unit to stock, or advance its status to explore fulfilment.

Each visitor gets a temporary store with its own orders and inventory. The demonstration uses fictional delivery details and cash-on-delivery simulation. No shipment or payment is initiated.

## From the design audit to the shop floor

| Problem | Design and engineering decision |
| --- | --- |
| Product images and item names did not always match. | Corrected the image mapping and gave each product its own shareable detail page. |
| Variant prices were hard to compare on small screens. | Grouped variants under one product, added category filters and price sorting, and arranged the phone view as compact product rows. |
| Staff could see orders but lacked delivery information. | Connected the fulfilment queue to receipts, delivery details and the next available status. |
| A checkout retry could affect billing and stock twice. | Bound each request key to its basket and recorded the order and stock movements in a single database transaction. |

## How the order works

The storefront requests a server-calculated quote. At checkout the application rechecks the variant, current stock, coupon and total. A successful order creates a receipt and stock movement. Cancellation before shipment records a reversal. Delivery marks the simulated COD amount as collected.

The application uses Python WSGI, a versioned JSON API, SQLite, HTML, CSS and JavaScript. Checkout tests cover retries, conflicting requests, price changes, concurrent purchases of the last unit, cancellation and fulfilment. The storefront and staff workflows were exercised at 390px and 1440px widths.

![Store operations with order queue, inventory and product catalog](screens/admin.jpg)

## বাংলায় এক মিনিটের ডেমো

একটি নোটবুক ব্যাগে নিন, ডেলিভারি জেলা হিসেবে **Dhaka** লিখুন এবং **STUDIO10** কুপন দিন। নমুনা অর্ডারের রসিদ পাওয়ার পর একই ব্রাউজারে অ্যাডমিন প্যানেল খুলুন। সেখানে অর্ডার নিশ্চিত করা, ডেলিভারির ধাপ এগিয়ে নেওয়া এবং মজুতের পরিবর্তন দেখা যায়। ডেমোতে ব্যক্তিগত নাম, ফোন বা ঠিকানা দেওয়ার প্রয়োজন নেই।

**Project scope.** This release demonstrates a single store and a COD workflow. Online gateway payments, courier integrations and multi-store management are outside the demonstrated release.

## Engineering case study

[Technical design, workflows, API contracts and acceptance scenarios](engineering-study/README.md) · [Public portfolio page](https://thisrobiul.github.io/shebayantechnology-software-portfolio/studies/shebayan-ecommerce-case-study/)
