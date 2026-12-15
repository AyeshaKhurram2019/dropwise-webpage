# Dropwise – Smart Rainwater Harvesting & Savings Calculator

### 💧 About the Project

**Dropwise** is a web-based rainwater harvesting and savings calculator designed to promote water conservation and sustainable water management in Pakistan.

The application helps users estimate how much rainwater they can collect from their rooftops, calculate suitable water tank capacity, and understand the potential financial savings from installing a rainwater harvesting system.

It provides a simple and interactive platform to understand the benefits of collecting and storing rainwater.

### 🎯 Project Objectives

- Promote rainwater harvesting and water conservation.
- Estimate the amount of rainwater that can be collected from rooftops.
- Help users calculate suitable water storage capacity.
- Estimate financial savings and system payback period.
- Increase awareness about sustainable water management.

### ✨ Key Features

1. **Home:** Introduction to rainwater harvesting and the Dropwise project.
2. **Harvest Calculator:** Estimates rainwater collection based on roof area, rainfall, and roof material.
3. **City Rainfall:** Provides estimated rainfall profiles for selected cities in Pakistan.
4. **System Guide:** Explains the components and working of a rainwater harvesting system.
5. **Tank & ROI:** Estimates tank capacity, potential savings, and payback period.
6. **Eco Quiz:** An interactive quiz to test knowledge about water conservation.
7. **Project & Contact:** Provides project information and contact details.

### 🏠 Roof Materials and Runoff Coefficients

Different roofing materials collect different amounts of rainwater.

| Roof Material | Runoff Coefficient |
|---|---:|
| Metal Sheet | 90% |
| Concrete / RCC | 85% |
| Clay / Concrete Tiles | 80% |
| Asphalt Shingles | 75% |

### 🧮 Rainwater Harvesting Formula

Dropwise uses the following formula to estimate the amount of harvestable rainwater:

**Harvested Water (Litres) = Roof Area (m²) × Rainfall (mm) × Runoff Coefficient × (1 − First Flush Loss)**

The calculator considers a **10% first-flush loss** to account for the initial rainwater diverted to remove dust and debris from the rooftop.

### 📏 Unit Conversions

The application supports different roof area measurement units.

| Unit | Conversion |
|---|---:|
| 1 Marla | 25.2929 m² |
| 1 Square Foot | 0.092903 m² |
| 1 mm Rainfall over 1 m² | 1 Litre |

### 🌧️ City Rainfall Profiles

Dropwise includes estimated rainfall profiles for five major cities in Pakistan:

- Islamabad
- Lahore
- Karachi
- Peshawar
- Quetta

These profiles help users estimate rainwater harvesting potential according to their selected city.

**Note:** Rainfall values are estimates provided within the application and are not live weather data.

### 🚰 Tank Capacity Estimation

The application estimates the recommended water tank capacity based on:

- Number of household members
- Daily water consumption
- Number of dry days

The calculation uses an estimated daily water consumption of **135 litres per person**.

The estimated tank capacity is rounded to the nearest 500 litres.

### 💰 Savings and Return on Investment (ROI)

Dropwise also helps users understand the financial benefits of rainwater harvesting.

It estimates:

- Potential annual water savings
- Estimated tanker water cost
- Initial system installation cost
- Payback period

**Payback Period Formula:**

Payback Period = Initial Setup Cost ÷ Annual Savings

These calculations provide an estimated financial overview of the benefits of installing a rainwater harvesting system.

### 📊 Visual Analysis

The application includes visual comparisons to help users understand different rainfall conditions.

It provides:

- Low rainfall scenario (50%)
- Normal rainfall scenario (100%)
- Heavy rainfall scenario (150%)
- 12-month estimated rainwater yield chart

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Calculations and interactive features |

### 🏗️ Project Architecture

Dropwise is developed as a frontend-based web application.

- HTML5 structures the website content.
- CSS3 handles styling, layouts, and responsive design using Grid and Flexbox.
- JavaScript manages calculations, navigation, theme switching, and interactive features.

The application runs directly in a web browser and does not require a backend or database.

### 🚀 Getting Started

**Run the project locally:**

1. Download or clone this repository.
2. Open the project folder.
3. Locate the `index.html` file.
4. Open `index.html` in any modern web browser.
5. Start exploring the Dropwise features.

### 🌐 Deployment Using GitHub Pages

The project can be hosted for free using GitHub Pages.

1. Upload the project files to a GitHub repository.
2. Make sure the main HTML file is named `index.html`.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose the `main` branch and `/ (root)` folder.
7. Click **Save**.

GitHub Pages will publish the website and provide a public link.

### 🌱 Environmental Impact

Rainwater harvesting can contribute to sustainable water management by:

- Reducing dependence on external water supplies.
- Providing an additional source of water for household use.
- Reducing surface runoff.
- Supporting groundwater recharge when suitable recharge methods are used.
- Promoting awareness about responsible water consumption.

### 🔮 Future Improvements

Possible future enhancements include:

- Integration with live weather and rainfall APIs.
- More city rainfall profiles.
- Advanced water demand analysis.
- Detailed cost estimation for different harvesting systems.
- User accounts and saved calculations.
- Backend and database integration.

### 📌 Important Note

Dropwise is an educational and estimation-based web application. Its rainfall, water collection, tank capacity, and financial results are estimates and may differ from actual conditions.

### 👩‍💻 Project Vision

**Our vision is to make rainwater harvesting easier to understand, calculate, and adopt — helping communities move towards a more sustainable water future.**

---

**Dropwise – Every Drop Counts! 💧**
