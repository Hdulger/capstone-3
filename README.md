## EasyShop – E-Commerce REST API 

EasyShop is an e-commerce application that provides a REST API for an online store, allowing customers to browse and filter products while administrators can manage the product catalog and categories.

The application integrates a provided web interface with a Spring Boot backend and a MySQL database to manage and retrieve data.

**Features**
- Browse a catalog of products across different categories. 
- Filter products by category, price range, and color.
- Login as a user or administrator.
- Manage product categories using REST API endpoints.
- Create, update, and delete products with administrator privileges.

## Completed Phases
**Phase 1-Category Management**
- Retrieve all categories or a specific category by ID.
- Retrieve products belonging to a category.
- Restrict category creation, updates, and deletion to administrators.

**Phase 2-Bug Fixes**
- Fixed the search logic that incorrectly excluded nonfeatured products.
- Fixed the update logic to ensure changes to product stock quantities are saved.


**How To Run the Project**
- Download IntelliJ if needed.
- Clone the repository
- Open the capstone-3 folder in IntelliJ IDEA.
- Select Setup SDK and choose a compatible JDK.
- Click Load.
- Open and run create_database_easyshop.sql in MySQL Workbench.
- Run ECommerceApplication.java in IntelliJ.
- Open index.html in frontend folder and run it.
- Use insomnia to test API request.

**API Testing** <br>
Insomnia was used to test category operations, product search, product updates, and role-based authorization.

**Future Improvements** <br>
In this project, I completed the two required phases: Category Management and Bug Fixes. I plan to continue developing the application by implementing the following optional phases:
- Phase 3: Shopping Cart
- Phase 4: User Profile
- Phase 5: Checkout