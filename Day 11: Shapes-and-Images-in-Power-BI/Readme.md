# 📊 Power BI - Shapes and Images

## 1. Overview

Shapes and Images in Power BI are design elements used to improve report structure, visual presentation, branding, navigation, and user experience.

While charts and tables communicate data, shapes and images help organize and present that information effectively.

---

## 2. What are Shapes in Power BI?

Shapes are built-in design elements that help structure report pages, highlight information, and support navigation.

| Shape | Application |
|---|---|
| Rectangle | Dashboard headers and sections |
| Rounded Rectangle | Buttons and KPI backgrounds |
| Circle / Oval | Indicators and highlights |
| Triangle | Alerts and indicators |
| Arrow | Navigation and information flow |
| Line | Section separation |
| Dashed Line | Visual boundaries |

### Benefits

- Organize report content
- Highlight important KPIs
- Create visual separation
- Improve report navigation
- Maintain consistent layouts

---

## 3. What are Images in Power BI?

Images are visual elements used to enhance branding, presentation, and communication.

| Image Type | Application |
|---|---|
| Company Logo | Corporate branding |
| Background Image | Report theme |
| Icons | Navigation and indicators |
| Banner | Dashboard header |
| Product Image | Product analysis |
| Illustration | Visual explanation |

Images should support the analytical purpose without distracting users from important data.

---

## 4. How to Insert Shapes and Images

### Insert Shapes

1. Open Power BI Desktop.
2. Navigate to the Insert tab.
3. Select Shapes.
4. Choose the required shape.
5. Customize fill, border, size, and transparency.
6. Position and align the shape.
7. Configure actions if required and supported.

### Insert Images

1. Navigate to the Insert tab.
2. Select Image.
3. Choose the required image file.
4. Resize and position the image.
5. Configure available formatting options.
6. Maintain consistency with the report theme.

---

## 5. How is Power Query Related to Shapes and Images?

Power Query and report design serve complementary purposes in Power BI.

| Power Query | Shapes and Images |
|---|---|
| Data preparation | Report presentation |
| Removes errors | Organizes report sections |
| Transforms columns | Highlights information |
| Standardizes data | Improves branding |
| Prepares image URLs | Supports visual presentation |

Power Query does not directly design shapes or position images on the report canvas.

However, it can prepare image-related data by:

- Cleaning image URLs
- Combining URL components
- Standardizing product identifiers
- Removing invalid or missing image references
- Preparing product and employee image columns

After loading the data, appropriate fields can be categorized as Image URL and displayed in supported visuals.

### Overall Workflow

`Raw Data → Power Query → Data Model → Visualizations → Report Design`

---

## 6. Shapes, Images and Interactivity

Supported actions can make shapes and images part of an interactive reporting experience.

### Common Applications

- Page navigation
- Bookmark navigation
- Reset filter bookmarks
- Home and back navigation
- External web links

Example navigation structure:

`Overview | Sales | Customers | Products | Regions`

Actions must be configured for supported elements to provide interactivity.

---

## 7. Real-World Business Applications

| Business Area | Application |
|---|---|
| Sales Analytics | Highlight sales and profit KPIs |
| Financial Reporting | Separate revenue and expense sections |
| HR Analytics | Organize employee information |
| Marketing Analytics | Display campaign branding |
| Product Analytics | Display product images |
| Executive Reporting | Create structured KPI summaries |
| Corporate Reporting | Maintain brand consistency |

---

## 8. Hands-On Dashboard Example

### Objective

Design a professional Sales Performance Report.

### Dashboard Components

**Header**

- Company logo
- Report title
- Background shape

**KPI Section**

- Total Sales
- Total Orders
- Total Customers
- Total Profit

**Navigation Panel**

- Overview
- Sales
- Customers
- Products
- Regions

**Analysis Section**

- Sales Trend Chart
- Sales by Category
- Date, Category and Region slicers

Use shapes to group report components and images to support branding and navigation.

---

## 9. Dashboard Design Best Practices

- Maintain a consistent color palette.
- Use appropriate contrast and readable icons.
- Align elements using consistent spacing.
- Use shapes to establish visual hierarchy.
- Avoid excessive decorative images.
- Use the Selection pane to manage overlapping elements.
- Add meaningful alternative text where appropriate.
- Configure and test navigation actions.
- Optimize image sizes.

---

## 10. Frequently Asked Questions

**Q1. Why are shapes used in Power BI?**

To organize content, highlight important information, separate sections, and support navigation.

**Q2. Can images display data dynamically?**

Yes. Image URL fields can display data-driven images in supported visuals.

**Q3. Can shapes work as navigation buttons?**

Yes, when supported navigation actions are configured.

**Q4. Is Power Query responsible for dashboard design?**

No. Power Query prepares data, while report design is performed on the report canvas.

**Q5. Do shapes and images replace charts?**

No. They complement charts by improving structure, presentation, and usability.

**Q6. What are their business applications?**

Executive dashboards, sales reports, financial reporting, HR analytics, product catalogs, and corporate branding.

---

## 11. Key Takeaways

- Shapes improve report structure and organization.
- Images enhance branding and visual communication.
- Power Query provides clean and consistent data.
- Configured actions improve report navigation.
- Effective design prioritizes usability and analytical clarity.

---

## Tools & Concepts Covered

- Microsoft Power BI
- Power Query
- Shapes and Images
- Image URL
- Report Navigation
- Bookmarks
- KPI Cards
- Selection Pane
- Dashboard Design
- Data Visualization
- Business Intelligence
