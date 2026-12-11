# laundry-planner

A personal laundry management and washing optimization web application designed for the AEG 7000 LAVAMAT (1–9 kg) washing machine.

The main objective is to find the safest and most efficient way to divide all garments in the laundry basket into washing loads, minimizing the number of machines while respecting garment care requirements.

1. Main Features

Personal Garment Library

- Save garments with all their characteristics.
- Edit and delete saved garments.
- Reuse saved garments in future laundry sessions.
- Maintain a personal garment database.

Laundry Basket

- Add garments from the personal library.
- Add temporary garments directly to the basket without saving them.
- Remove individual garments.
- Keep the basket separate from the personal library.
- Save basket data locally between sessions.

Garment Characteristics

Each garment can include:

Characteristic| Options
Fabric type| Cotton, linen, polyester, nylon, silk, wool, denim, fleece, elastane, blends
Color| White, light, dark, colorful
Condition| New / previously washed
Thickness| Thin, regular, thick
Special care| Standard / requires separate washing
Item category| Regular garments, duvets and blankets, outdoor garments

Garments may contain multiple fabric types. Compatibility must consider all constituent fabrics.

Important: Users are not required to define fabric compatibility. The application is responsible for maintaining and applying the compatibility knowledge base.

2. Washing Machine Configuration

The application supports the following washing programs and machine settings.

Program| Temperature (°C)| Spin speed (RPM)
COTTONS| 20, 30, 40, 50, 60| 400, 600, 800, 1000, 1200, 1400
SYNTHETICS| 20, 30, 40, 50, 60| 400, 600, 800, 1000, 1200
DELICATES| 20, 30, 40| 400, 600, 800, 1000, 1200
WOOL/SILK| 20, 30, 40| 400, 600, 800, 1000, 1200
JEANS| 20, 30, 40, 50, 60| 400, 600, 800, 1000, 1200
DUVET| 20, 30, 40, 50, 60| 400, 600, 800
OUTDOOR| 20, 30, 40| 400, 600, 800, 1000, 1200

The application must never recommend a temperature or spin speed that is not supported by the selected washing program.

3. Optimization Algorithm

The algorithm is designed to solve a garment grouping and washing optimization problem.

Primary Objective

Minimize the total number of washing loads while ensuring that all garments within each load can safely share:

- The same washing program.
- The same temperature.
- The same spin speed.

Compatibility Rules

The algorithm must automatically consider:

1. Fabric compatibility.
2. Color transfer and color separation.
3. New versus previously washed garments.
4. Fabric thickness and mechanical sensitivity.
5. Special garment-care requirements.
6. Fiber shedding and lint transfer.
7. Garments containing multiple fabric types.
8. Manufacturer care-label restrictions.

Optimization Requirements

- Evaluate possible garment combinations.
- Identify common washing settings for each group.
- Respect all program-specific temperature and RPM limitations.
- Minimize the number of washing loads.
- Prioritize garment protection over reducing the number of loads.
- Never combine garments when no safe common washing configuration exists.

No garment weight entry or load-weight estimation is required.

4. Results

For every calculated washing load, display:

- Washing machine number.
- Selected washing program.
- Recommended temperature.
- Recommended spin speed.
- List of garments assigned to the load.
- Special care instructions, including fabric softener compatibility when available.

5. Data Storage

The application uses browser LocalStorage.

- Saved garments remain available between sessions on the same browser.
- Laundry basket data is stored locally.
- No backend database is currently required.

Data synchronization between devices is a potential future feature.

6. Technology Stack

- HTML5
- CSS3
- JavaScript
- LocalStorage
- Responsive design
- Hebrew RTL interface
- GitHub Pages hosting

The application is designed as a lightweight web application without external dependencies.

7. Deployment

The application can be hosted using GitHub Pages.

1. Upload the application file as "index.html".
2. Open the repository Settings.
3. Select Pages.
4. Choose Deploy from a branch.
5. Select the "main" branch.
6. Select the root folder ("/").
7. Save and access the published URL.

8. Future Development

Planned improvements include:

- Advanced fabric compatibility knowledge base.
- Support for garments containing multiple fabric types.
- More accurate global optimization algorithms.
- Care-label recognition.
- Automatic fabric-softener recommendations.
- Improved color-transfer and lint-transfer prevention.
- Persistent backup and data synchronization.
- Progressive Web App (PWA) support.
- Laundry history and statistics.

9. Safety Principles

The application follows a conservative washing philosophy.

- Garment protection is more important than minimizing machine count.
- Manufacturer care-label instructions take priority.
- Unknown fabric combinations must not automatically be considered safe.
- Unsupported machine settings must never be recommended.
- When compatibility cannot be established, garments should be separated.

Project Information

Project: Laundry Planner
Machine: AEG 7000 LAVAMAT
Platform: Web Application
Interface Language: Hebrew
Deployment: GitHub Pages
License: To be determined
