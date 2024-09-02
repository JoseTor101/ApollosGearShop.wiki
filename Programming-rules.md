# General recommendations
- Follow clean code principles
- Don't repeat yourself


# 1. Controllers
* No Direct Output in Controllers: Never use echo or print statements in controllers. All output should be handled via views or JSON responses.
* Use Dependency Injection: Utilize Laravel's dependency injection for injecting services and dependencies into your controllers, avoiding the use of facades within methods whenever possible.
* Follow RESTful Conventions: Adhere to RESTful principles by naming your controller methods appropriately (index, show, store, update, destroy).
* Avoid Business Logic in Controllers: Controllers should delegate business logic to service classes or models, keeping the controllers thin and focused on handling HTTP requests.

# 2. Models
* Keep Models Clean: Models should only contain the properties and methods that relate to the database table they represent. Avoid placing business logic or heavy processing in models.
* Use Eloquent Relationships: Leverage Eloquent's built-in relationship methods (e.g., hasOne, belongsTo, hasMany) to define relationships between models.
* Mass Assignment Protection: Use $fillable or $guarded properties to protect against mass assignment vulnerabilities.
* Scope Queries: Utilize query scopes for reusable query logic, making your queries more readable and reusable across the application.

# 3. Views
* Blade Templates Only: All views must be created using Blade templating engine. Do not mix PHP directly within Blade templates; use Blade's syntax instead.
* Extend from Layouts: All views should extend from a base layout, typically layouts.app. This ensures a consistent look and feel across the application.
* Avoid Logic in Views: Business logic should not be present in views. Keep views focused on presentation, using Blade's control structures (@if, @foreach) sparingly and appropriately.
* Pass Data from Controllers: Data used in views should be passed from controllers or view composers, not hardcoded into the view files.
* Access information from model with its corresponding getters and setters 

# 4. Routes
* Route to Controllers: Every route must be associated with a controller method. Avoid using closures in route definitions, as they are harder to test and maintain.
* Group Related Routes: Use route groups to organize related routes, applying middleware, prefixes, or namespaces where appropriate.
* RESTful Routes: Define routes following RESTful conventions, keeping route definitions concise and meaningful.
* Named Routes: Always use named routes for easier referencing and maintenance within views and controllers.