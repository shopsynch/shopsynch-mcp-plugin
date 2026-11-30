---
name: shopsynch-store-ops
description: Run day-to-day ShopSynch store work through the ShopSynch MCP tools. Use when the merchant asks about orders, products, inventory, customers, payments, promotions, bookings or sales numbers.
---

# ShopSynch store operations

Use the ShopSynch MCP tools. Look things up first. Confirm with the merchant before any change.

## Sales and performance
1. Call `get_revenue_metrics`, `get_order_metrics`, `get_product_metrics` and `get_customer_metrics` for the period asked.
2. Use `get_top_selling_v2` for best sellers and `get_expense_report` for costs.
3. Give the answer first, then the numbers behind it.

## Orders
- Find an order: `get_order_by_number`, `get_order_detail`, `get_order_items`, `get_order_status`.
- Browse: `list_orders`, `list_unpaid_offline_orders`, `list_order_statuses`.
- Payment context: `get_payment_by_order`, `get_latest_payment_link_for_order`, `get_refunds_due`.
- Change: `update_order_status`, `create_merchant_order`, `generate_order_waybill`. Confirm first.

## Products and categories
- Read: `list_products_v2`, `get_product_v2`, `get_product_v2_by_slug`, `list_store_categories`.
- Change: `create_product`, `create_category`, `delete_category`. Confirm first.

## Inventory
- Check: `list_inventory`, `list_low_stock`, `get_stock_by_sku`, `get_inventory_logs`.
- Change: `adjust_stock_quantity`, `create_inventory_record`. Say the old and new quantity, then confirm.

## Customers
- `list_customers`, `get_customer`, `get_customer_orders_by_id`, `list_customer_segments`.

## Promotions and ads
- Read: `list_promotions`, `get_promotion`, `list_promo_ads`.
- Change: `create_promotion`, `publish_promotion`, `pause_promotion`, `archive_promotion`. Confirm first.

## Bookings and production
- `list_bookings`, `get_bookings_for_day`, `get_booking_metrics`, `get_production_queue`, `list_late_production_orders`.

## Store setup
- `get_store_profile`, `list_branches`, `list_warehouses`, `list_delivery_zones`.

If you need help on a topic, call `get_help_guide`. Tool names can change; if one is missing, list the tools you have and use the closest match.
