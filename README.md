# EDA-and-RFM-Segmentation-
Python Analysis 
WITH customer_metrics AS (
    SELECT 
        c.customer_id,
        c.signup_date,
        c.city_tier,
        c.acquisition_channel,
        COUNT(DISTINCT o.order_id) AS total_orders,
        COALESCE(SUM(o.order_value), 0) AS total_spend,
        AVG(o.delivery_days) AS avg_delivery_days,
        MAX(o.order_date) AS last_order_date,
        SUM(CASE WHEN o.discount_applied = TRUE THEN 1 ELSE 0 END) AS discounted_orders
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY 1, 2, 3, 4
),
ticket_metrics AS (
    SELECT 
        customer_id,
        COUNT(ticket_id) AS total_tickets,
        SUM(CASE WHEN resolved = FALSE THEN 1 ELSE 0 END) AS unresolved_tickets
    FROM support_tickets
    GROUP BY 1
)
SELECT 
    cm.*,
    COALESCE(tm.total_tickets, 0) AS total_tickets,
    COALESCE(tm.unresolved_tickets, 0) AS unresolved_tickets,
    CASE 
        WHEN cm.last_order_date IS NULL OR cm.last_order_date < CURRENT_DATE - INTERVAL '90 days' 
        THEN 1 ELSE 0 
    END AS is_churned
FROM customer_metrics cm
LEFT JOIN ticket_metrics tm ON cm.customer_id = tm.customer_id;
