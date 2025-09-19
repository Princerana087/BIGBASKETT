# BIGBASKETT
🛒 BigBasket Data Analysis – Colab Notebook
📌 Overview

This project explores the BigBasket product dataset using Python.
It covers data inspection, cleaning, and visualization to understand product categories, prices, and discounts.

🗂️ Dataset Details

Rows: 8208

Columns: 9

Features:

📦 ProductName – Name of the product

🏷️ Brand – Brand label

💰 Price – Original price

🏷️ DiscountPrice – Discounted price

🖼️ Image_Url – Product image link

⚖️ Quantity – Weight/Unit

🛍️ Category – Main category (e.g., Fruits, Beauty & Hygiene)

🔖 SubCategory – Subdivision of category

🌐 Absolute_Url – Product page link

🔧 Libraries Used

🐼 Pandas → Data handling

📊 Matplotlib → Graphs & plots

🎨 Seaborn → Advanced visualizations

📈 Analysis Performed

✅ Data inspection (head(), tail(), info(), isnull(), nunique())

✅ Handling duplicates & missing values

✅ Frequency counts for categories

📊 Visualizations:

Bar plot → Top 10 categories

Histogram → Price distribution

Boxplot → Outlier detection in pricing

📊 Key Insights

Beauty & Hygiene 🧴 had the highest number of products (~3789).

Other top categories:

🥕 Fruits & Vegetables – 117

🍫 Snacks & Branded Foods – 408

🍚 Foodgrains, Oil & Masala – 718

Discounts are significant in multiple categories, showing strong pricing strategies.

🚀 Next Steps

🧹 Further clean inconsistent product entries

🔍 Compare Price vs DiscountPrice trends

🧠 Apply clustering or recommendation models for product insights

📊 Build interactive dashboards for visualization
