# SQL Fundamentals

## Learning Objectives

By the end of this lesson, you will be able to:

- Insert seed data into relational database tables while maintaining referential integrity
- Execute basic CRUD (Create, Read, Update, Delete) operations in PostgreSQL
- Implement advanced filtering techniques using WHERE clauses and comparison operators
- Understand and apply PostgreSQL data type constraints and validation rules

## Table of Contents

1. [Seeding the Recipe Database](#seeding-the-recipe-database-25-minutes)
2. [CRUD Operations](#crud-operations-25-minutes)
3. [Filtering and Querying Data](#filtering-and-querying-data-25-minutes)
4. [Data Type Constraints and Validation](#data-type-constraints-and-validation-25-minutes)
5. [Summary](#summary-10-minutes)

---

### Seeding the Recipe Database (25 minutes)

Before we can practice SQL operations, we need to populate our database with sample data. Seeding involves inserting
initial data that provides a foundation for testing and development. When seeding relational databases, it's crucial to
insert data in the correct order to respect foreign key dependencies.
```mermaid
flowchart TD
  A[users] --> B[profiles]
  A --> C[recipe_categories]
  C --> D[recipes]
```

**Step 1: Insert 10 Users**

We start with the users table since other tables depend on it:

```sql
-- Clear existing data (optional, for fresh start)
DELETE FROM recipes;
DELETE FROM recipe_categories;
DELETE FROM profiles;
DELETE FROM users;

-- Reset sequences (optional, to start IDs from 1)
ALTER SEQUENCE users_user_id_seq RESTART WITH 1;
ALTER SEQUENCE profiles_profile_id_seq RESTART WITH 1;
ALTER SEQUENCE recipe_categories_category_id_seq RESTART WITH 1;
ALTER SEQUENCE recipes_recipe_id_seq RESTART WITH 1;

-- Insert 10 sample users
INSERT INTO users (username, email, password_hash) VALUES
('chef_mario', 'mario@recipes.com', 'hashed_password_123'),
('baker_sarah', 'sarah@bakery.com', 'hashed_password_456'),
('home_cook_john', 'john@homecook.com', 'hashed_password_789'),
('spice_master', 'spices@flavors.com', 'hashed_password_abc'),
('healthy_chef', 'healthy@nutrition.com', 'hashed_password_def'),
('pasta_lover', 'pasta@italian.com', 'hashed_password_ghi'),
('dessert_queen', 'desserts@sweet.com', 'hashed_password_jkl'),
('grill_master', 'grill@bbq.com', 'hashed_password_mno'),
('vegan_cook', 'vegan@plants.com', 'hashed_password_pqr'),
('comfort_food', 'comfort@homestyle.com', 'hashed_password_stu');

-- Verify users were inserted
SELECT COUNT(*) as user_count FROM users;
SELECT * FROM users;
```

**Step 2: Insert 10 User Profiles**

After users are created, we can add their profiles:

```sql
-- Insert 10 user profiles
INSERT INTO profiles (user_id, first_name, last_name, bio, date_of_birth) VALUES
(1, 'Mario', 'Rossi', 'Professional chef with 15 years of experience in Italian cuisine', '1985-03-15'),
(2, 'Sarah', 'Johnson', 'Passionate baker specializing in artisan breads and pastries', '1990-07-22'),
(3, 'John', 'Smith', 'Home cooking enthusiast who loves creating family-friendly meals', '1982-11-08'),
(4, 'Raj', 'Patel', 'Spice expert with deep knowledge of Indian and Asian cuisines', '1988-05-03'),
(5, 'Emma', 'Wilson', 'Nutritionist and healthy cooking advocate', '1992-09-12'),
(6, 'Tony', 'Romano', 'Third-generation Italian cook specializing in pasta dishes', '1987-12-25'),
(7, 'Lisa', 'Chen', 'Pastry chef with expertise in French and Asian desserts', '1989-06-18'),
(8, 'Mike', 'Thompson', 'BBQ enthusiast and outdoor cooking specialist', '1983-04-07'),
(9, 'Anna', 'Green', 'Plant-based chef promoting sustainable cooking', '1991-11-30'),
(10, 'Robert', 'Miller', 'Traditional American cuisine expert', '1978-02-14');

-- Verify profiles were inserted
SELECT COUNT(*) as profile_count FROM profiles;
SELECT * FROM profiles;
```

**Step 3: Insert 10 Recipe Categories**

Next, we create recipe categories for organizing recipes:

```sql
-- Insert 10 recipe categories
INSERT INTO recipe_categories (user_id, category_name, description) VALUES
(1, 'Italian Classics', 'Traditional Italian recipes passed down through generations'),
(2, 'Artisan Breads', 'Handcrafted bread recipes with detailed techniques'),
(3, 'Family Favorites', 'Kid-friendly meals that everyone will enjoy'),
(4, 'Spice Blends', 'Custom spice mixtures and their applications'),
(5, 'Healthy Options', 'Nutritious recipes for conscious eating'),
(6, 'Pasta Perfection', 'Various pasta dishes from around the world'),
(7, 'Sweet Treats', 'Delightful desserts and baked goods'),
(8, 'Grilled Delights', 'BBQ and grilled food recipes'),
(9, 'Plant-Based', 'Delicious vegan and vegetarian recipes'),
(10, 'Comfort Classics', 'Traditional comfort food recipes');

-- Verify categories were inserted
SELECT COUNT(*) as category_count FROM recipe_categories;
SELECT * FROM recipe_categories;
```

**Step 4: Insert 10 Recipes**

Finally, we add individual recipes to the categories:

```sql
-- Insert 10 sample recipes
INSERT INTO recipes (category_id, recipe_name, description, instructions, prep_time, cook_time, servings, difficulty_level) VALUES
(1, 'Classic Spaghetti Carbonara', 'Authentic Roman pasta dish with eggs, cheese, and pancetta', 
 'Cook spaghetti al dente. In a bowl, whisk eggs with grated Pecorino Romano. Cook pancetta until crispy. Combine hot pasta with pancetta, remove from heat, add egg mixture while tossing to create creamy sauce. Season with black pepper.', 
 15, 15, 4, 'Medium'),

(2, 'Rustic Sourdough Bread', 'Artisan sourdough with crispy crust and open crumb',
 'Mix sourdough starter with flour and water. Perform series of folds during bulk fermentation. Shape loaf, proof overnight, then bake in Dutch oven with steam.',
 45, 240, 8, 'Hard'),

(3, 'Chicken Nuggets', 'Homemade crispy chicken nuggets kids love',
 'Cut chicken into bite-sized pieces. Set up breading station with flour, beaten eggs, and breadcrumbs. Bread chicken pieces and bake until golden and cooked through.',
 25, 18, 6, 'Easy'),

(4, 'Garam Masala', 'Aromatic spice blend for Indian cooking',
 'Toast whole spices in dry pan until fragrant. Cool completely, then grind in spice grinder until fine. Store in airtight container.',
 10, 5, 16, 'Easy'),

(5, 'Quinoa Buddha Bowl', 'Nutritious bowl with quinoa, vegetables, and tahini dressing',
 'Cook quinoa according to package directions. Roast vegetables until tender. Prepare tahini dressing with lemon juice and garlic. Assemble bowl with quinoa, vegetables, and dressing.',
 20, 25, 2, 'Easy'),

(6, 'Fettuccine Alfredo', 'Creamy pasta dish with butter and parmesan',
 'Cook fettuccine until al dente. In a large pan, melt butter and add heavy cream. Gradually whisk in grated parmesan cheese. Toss with pasta and season with pepper.',
 10, 12, 4, 'Medium'),

(7, 'Chocolate Chip Cookies', 'Classic chewy cookies with chocolate chips',
 'Cream butter and sugars, add eggs and vanilla. Mix in flour, baking soda, and salt. Fold in chocolate chips. Drop on baking sheet and bake until golden.',
 20, 12, 24, 'Easy'),

(8, 'BBQ Ribs', 'Tender pork ribs with smoky barbecue sauce',
 'Season ribs with dry rub. Smoke at low temperature for 4-5 hours. Brush with BBQ sauce in final hour. Let rest before serving.',
 30, 300, 6, 'Hard'),

(9, 'Lentil Curry', 'Hearty plant-based curry with red lentils',
 'Sauté onions, garlic, and spices. Add lentils, coconut milk, and vegetable broth. Simmer until lentils are tender. Finish with fresh cilantro.',
 15, 30, 4, 'Medium'),

(10, 'Mac and Cheese', 'Classic creamy macaroni and cheese',
 'Cook macaroni until al dente. Make cheese sauce with butter, flour, milk, and cheese. Combine pasta and sauce. Top with breadcrumbs and bake until golden.',
 20, 25, 8, 'Easy');

-- Verify recipes were inserted
SELECT COUNT(*) as recipe_count FROM recipes;
SELECT * FROM recipes;
```

**Verification of Seeded Data**

Let's verify all our data was inserted correctly:

```sql
-- Check record counts for all tables
SELECT 'Users' as table_name, COUNT(*) as record_count FROM users
UNION ALL
SELECT 'Profiles', COUNT(*) FROM profiles
UNION ALL
SELECT 'Categories', COUNT(*) FROM recipe_categories
UNION ALL
SELECT 'Recipes', COUNT(*) FROM recipes
ORDER BY table_name;

-- Quick overview of our seeded data
SELECT 'Data seeding completed successfully!' as status;
```

---

### CRUD Operations (25 minutes)

Now that we have seeded data in our database, we can practice the four fundamental database operations: Create, Read,
Update, and Delete. These operations form the foundation of database interactions.

```mermaid
graph LR
  C[Create] --> T[Table]
  R[Read] --> T
  U[Update] --> T
  D[Delete] --> T
```

**CREATE - Inserting New Data**

Let's add some new records to our existing data:

```sql
-- Insert a new user
INSERT INTO users (username, email, password_hash)
VALUES ('new_chef', 'newchef@recipes.com', 'hashed_password_new');

-- Insert a new profile for the new user (assuming the new user gets ID 11)
INSERT INTO profiles (user_id, first_name, last_name, bio, date_of_birth)
VALUES (11, 'Alex', 'Turner', 'Upcoming chef learning the basics', '1995-08-20');

-- Insert a new category
INSERT INTO recipe_categories (user_id, category_name, description)
VALUES (11, 'Quick Snacks', 'Fast and easy snack recipes');

-- Insert a new recipe
INSERT INTO recipes (category_id, recipe_name, description, instructions, prep_time, cook_time, servings, difficulty_level)
VALUES (11, 'Avocado Toast', 'Simple and healthy breakfast option', 
        'Toast bread, mash avocado with lemon juice, spread on toast, season with salt and pepper', 
        5, 3, 1, 'Easy');
```

**READ - Retrieving Data**

Let's practice different ways to read our seeded data:

```sql
-- Select all users
SELECT * FROM users;

-- Select specific columns
SELECT username, email FROM users;

-- Select with conditions
SELECT * FROM recipes WHERE difficulty_level = 'Easy';

-- Select with multiple conditions
SELECT recipe_name, prep_time, cook_time 
FROM recipes 
WHERE difficulty_level = 'Easy' AND servings >= 4;

-- Count records
SELECT COUNT(*) as easy_recipes FROM recipes WHERE difficulty_level = 'Easy';

-- Select with ordering
SELECT recipe_name, prep_time 
FROM recipes 
ORDER BY prep_time ASC 
LIMIT 5;
```

**UPDATE - Modifying Existing Data**

Let's update some of our existing records:

```sql
-- Update a user's email (let's update user ID 1)
UPDATE users 
SET email = 'mario.rossi@recipes.com',
    updated_at = CURRENT_TIMESTAMP
WHERE user_id = 1;

-- Update a recipe's difficulty level (let's update recipe ID 2)
UPDATE recipes 
SET difficulty_level = 'Medium',
    description = 'Artisan sourdough with crispy crust and open crumb - requires patience',
    updated_at = CURRENT_TIMESTAMP
WHERE recipe_id = 2;

-- Verify the updates
SELECT user_id, username, email FROM users WHERE user_id = 1;
SELECT recipe_id, recipe_name, difficulty_level, description FROM recipes WHERE recipe_id = 2;
```

**DELETE - Removing Data**

Let's practice deleting records (we'll delete some of the data we just added):

```sql
-- Delete the recipe we just added (ID 11)
DELETE FROM recipes WHERE recipe_id = 11;

-- Delete a category (this will also delete associated recipes due to CASCADE)
DELETE FROM recipe_categories WHERE category_id = 11;

-- Delete a profile
DELETE FROM profiles WHERE user_id = 11;

-- Delete the user we added
DELETE FROM users WHERE user_id = 11;

-- Verify the deletions
SELECT COUNT(*) as remaining_users FROM users;
SELECT COUNT(*) as remaining_recipes FROM recipes;
```

---

### Filtering and Querying Data (25 minutes)

Now that we have our seeded data, let's explore various filtering and querying techniques to find specific information.

```mermaid
graph TD
    Q[Query] -->|WHERE| F[Filter]
    Q -->|LIKE, IN, BETWEEN, NULL| A[Advanced Filtering]
```

**Basic Comparison Operators**

Using our seeded data to practice different comparison operations:

```sql
-- Find easy recipes
SELECT recipe_name, difficulty_level FROM recipes WHERE difficulty_level = 'Easy';

-- Find recipes that take more than 30 minutes to cook
SELECT recipe_name, cook_time FROM recipes WHERE cook_time > 30;

-- Find recipes that serve 4 or more people
SELECT recipe_name, servings FROM recipes WHERE servings >= 4;

-- Find users created before a specific date (if any)
SELECT username, created_at FROM users WHERE created_at <= '2024-01-01';
```

**Pattern Matching with LIKE**

Let's search through our recipe names and descriptions:

```sql
-- Find recipes with 'Chicken' in the name
SELECT recipe_name FROM recipes WHERE recipe_name LIKE '%Chicken%';

-- Find recipes with 'pasta' in the name (case-insensitive)
SELECT recipe_name FROM recipes WHERE recipe_name ILIKE '%pasta%';

-- Find categories starting with 'S'
SELECT category_name FROM recipe_categories WHERE category_name LIKE 'S%';

-- Find users with 'chef' in their username
SELECT username FROM users WHERE username LIKE '%chef%';
```

**Range Queries with BETWEEN**

Using BETWEEN to find recipes within specific ranges:

```sql
-- Find recipes with prep time between 10 and 30 minutes
SELECT recipe_name, prep_time 
FROM recipes 
WHERE prep_time BETWEEN 10 AND 30;

-- Find recipes that serve between 4 and 8 people
SELECT recipe_name, servings 
FROM recipes 
WHERE servings BETWEEN 4 AND 8;

-- Find profiles of people born in the 1980s
SELECT first_name, last_name, date_of_birth 
FROM profiles 
WHERE date_of_birth BETWEEN '1980-01-01' AND '1989-12-31';
```

**Working with Lists using IN**

Find records matching specific values:

```sql
-- Find recipes with specific difficulty levels
SELECT recipe_name, difficulty_level 
FROM recipes 
WHERE difficulty_level IN ('Easy', 'Medium');

-- Find specific users
SELECT username, email 
FROM users 
WHERE username IN ('chef_mario', 'baker_sarah', 'spice_master');

-- Find recipes that serve exactly 2, 4, or 6 people
SELECT recipe_name, servings 
FROM recipes 
WHERE servings IN (2, 4, 6);
```

**Handling NULL Values**

Check for missing information in our data:

```sql
-- Find recipes without descriptions (should be none in our seeded data)
SELECT recipe_name FROM recipes WHERE description IS NULL;

-- Find recipes with descriptions
SELECT recipe_name FROM recipes WHERE description IS NOT NULL;

-- Find profiles with complete information
SELECT first_name, last_name 
FROM profiles 
WHERE first_name IS NOT NULL 
AND last_name IS NOT NULL 
AND bio IS NOT NULL;
```

**Combining Conditions with Logical Operators**

Create complex queries using AND, OR, and NOT:

```sql
-- Find easy recipes that take less than 20 minutes total time
SELECT recipe_name, difficulty_level, (prep_time + cook_time) as total_time
FROM recipes 
WHERE difficulty_level = 'Easy' 
AND (prep_time + cook_time) < 20;

-- Find recipes that are either easy OR serve many people
SELECT recipe_name, difficulty_level, servings
FROM recipes 
WHERE difficulty_level = 'Easy' OR servings >= 8;

-- Find all recipes except hard ones
SELECT recipe_name, difficulty_level 
FROM recipes 
WHERE difficulty_level != 'Hard';

-- Complex condition: Easy recipes with short prep time OR any recipe serving large groups
SELECT recipe_name, difficulty_level, prep_time, servings
FROM recipes 
WHERE (difficulty_level = 'Easy' AND prep_time <= 15) 
OR servings >= 8;
```

**Using LIMIT and OFFSET for Pagination**

Control the number of results returned:

```sql
-- Get the first 5 recipes
SELECT recipe_name, difficulty_level FROM recipes LIMIT 5;

-- Get recipes 6-10 (skip first 5)
SELECT recipe_name, difficulty_level FROM recipes LIMIT 5 OFFSET 5;

-- Get the 3 quickest recipes to prepare
SELECT recipe_name, prep_time 
FROM recipes 
WHERE prep_time IS NOT NULL
ORDER BY prep_time ASC 
LIMIT 3;

-- Pagination example: "page 2" with 3 recipes per page
SELECT recipe_name, prep_time 
FROM recipes 
ORDER BY recipe_id 
LIMIT 3 OFFSET 3;
```

---

### Data Type Constraints and Validation (25 minutes)

Now let's explore how PostgreSQL enforces data integrity through various constraints using our existing data.

```mermaid
graph TD
    T[Table] -- PK --> PK[Primary Key]
    T -- FK --> FK[Foreign Key]
    T -- Unique --> U[UNIQUE]
    T -- Check --> C[CHECK]
    T -- Not Null --> NN[NOT NULL]
```

**Testing Primary Key Constraints**

Primary keys ensure each record is unique:

```sql
-- This will fail - cannot insert duplicate primary key
INSERT INTO users (user_id, username, email, password_hash)
VALUES (1, 'duplicate_user', 'duplicate@test.com', 'password');
-- Error: duplicate key value violates unique constraint "users_pkey"

-- This succeeds because we let SERIAL generate the ID
INSERT INTO users (username, email, password_hash)
VALUES ('test_user', 'test@example.com', 'password123');

-- Clean up the test user
DELETE FROM users WHERE username = 'test_user';
```

**Testing Foreign Key Constraints**

Foreign keys maintain relationships between tables:

```sql
-- This will fail - user_id 999 doesn't exist
INSERT INTO profiles (user_id, first_name, last_name)
VALUES (999, 'Invalid', 'User');
-- Error: insert or update on table "profiles" violates foreign key constraint

-- This will fail - category_id 999 doesn't exist
INSERT INTO recipes (category_id, recipe_name, instructions)
VALUES (999, 'Invalid Recipe', 'Some instructions');
-- Error: insert or update on table "recipes" violates foreign key constraint

-- These succeed because the foreign keys exist
INSERT INTO profiles (user_id, first_name, last_name)
VALUES (1, 'Test', 'Profile');

-- Clean up
DELETE FROM profiles WHERE first_name = 'Test' AND last_name = 'Profile';
```

**Testing UNIQUE Constraints**

UNIQUE constraints prevent duplicate values:

```sql
-- This will fail - username must be unique
INSERT INTO users (username, email, password_hash)
VALUES ('chef_mario', 'different@email.com', 'password');
-- Error: duplicate key value violates unique constraint "users_username_key"

-- This will fail - email must be unique
INSERT INTO users (username, email, password_hash)
VALUES ('different_user', 'mario@recipes.com', 'password');
-- Error: duplicate key value violates unique constraint "users_email_key"

-- Test composite unique constraint (user_id, category_name)
-- This will fail - user 1 already has 'Italian Classics'
INSERT INTO recipe_categories (user_id, category_name, description)
VALUES (1, 'Italian Classics', 'Different description');
-- Error: duplicate key value violates unique constraint
```

**Testing CHECK Constraints**

CHECK constraints validate data against specific conditions:

```sql
-- This will fail - invalid difficulty level
INSERT INTO recipes (category_id, recipe_name, instructions, difficulty_level)
VALUES (1, 'Test Recipe', 'Test instructions', 'Impossible');
-- Error: new row violates check constraint "recipes_difficulty_level_check"

-- This succeeds - valid difficulty level
INSERT INTO recipes (category_id, recipe_name, instructions, difficulty_level)
VALUES (1, 'Valid Recipe', 'Test instructions', 'Easy');

-- Clean up
DELETE FROM recipes WHERE recipe_name = 'Valid Recipe';

-- Let's add more CHECK constraints to demonstrate
ALTER TABLE recipes 
ADD CONSTRAINT check_positive_prep_time 
CHECK (prep_time >= 0);

ALTER TABLE recipes 
ADD CONSTRAINT check_positive_servings 
CHECK (servings > 0);

-- Test the new constraints
-- This will fail - negative prep time
INSERT INTO recipes (category_id, recipe_name, instructions, prep_time)
VALUES (1, 'Bad Recipe', 'Instructions', -5);
-- Error: new row violates check constraint "check_positive_prep_time"

-- This will fail - zero servings
INSERT INTO recipes (category_id, recipe_name, instructions, servings)
VALUES (1, 'Bad Recipe', 'Instructions', 0);
-- Error: new row violates check constraint "check_positive_servings"
```

**Testing NOT NULL Constraints**

NOT NULL constraints ensure required fields are always provided:

```sql
-- This will fail - recipe_name is required
INSERT INTO recipes (category_id, instructions)
VALUES (1, 'Some instructions');
-- Error: null value in column "recipe_name" violates not-null constraint

-- This will fail - username is required
INSERT INTO users (email, password_hash)
VALUES ('test@example.com', 'password');
-- Error: null value in column "username" violates not-null constraint

-- This succeeds - all required fields provided
INSERT INTO recipes (category_id, recipe_name, instructions)
VALUES (1, 'Complete Recipe', 'Detailed instructions');

-- Clean up
DELETE FROM recipes WHERE recipe_name = 'Complete Recipe';
```

**Testing Data Type Validation**

PostgreSQL automatically validates data types:

```sql
-- This will fail - cannot insert text into integer field
INSERT INTO recipes (category_id, recipe_name, instructions, prep_time)
VALUES (1, 'Test Recipe', 'Instructions', 'thirty minutes');
-- Error: invalid input syntax for type integer

-- This will fail - invalid date format
INSERT INTO profiles (user_id, first_name, last_name, date_of_birth)
VALUES (1, 'Test', 'User', '1990-13-45');
-- Error: date/time field value out of range

-- This will fail - cannot insert text into SERIAL field
INSERT INTO users (user_id, username, email, password_hash)
VALUES ('not_a_number', 'test_user', 'test@example.com', 'password');
-- Error: invalid input syntax for type integer

-- These succeed - correct data types
INSERT INTO recipes (category_id, recipe_name, instructions, prep_time)
VALUES (1, 'Proper Recipe', 'Instructions', 30);

INSERT INTO profiles (user_id, first_name, last_name, date_of_birth)
VALUES (2, 'Valid', 'User', '1990-05-15');

-- Clean up
DELETE FROM recipes WHERE recipe_name = 'Proper Recipe';
DELETE FROM profiles WHERE first_name = 'Valid' AND last_name = 'User';
```

**Viewing Constraint Information**

Let's examine the constraints on our tables:

```sql
-- View all constraints for our tables
SELECT 
    tc.table_name,
    tc.constraint_name,
    tc.constraint_type,
    kcu.column_name
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu 
    ON tc.constraint_name = kcu.constraint_name
WHERE tc.table_schema = 'public' 
    AND tc.table_name IN ('users', 'profiles', 'recipe_categories', 'recipes')
ORDER BY tc.table_name, tc.constraint_type;

-- View NOT NULL constraints
SELECT 
    table_name,
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'public' 
    AND table_name IN ('users', 'profiles', 'recipe_categories', 'recipes')
    AND is_nullable = 'NO'
ORDER BY table_name, column_name;
```

## Summary (10 minutes)

This lesson provided a hands-on approach to SQL fundamentals by first seeding our recipe database with comprehensive
test data, then using that data to practice essential database operations.

We began by inserting 10 records each into our users, profiles, recipe categories, and recipes tables, establishing a
realistic dataset that respects foreign key relationships and provides a solid foundation for learning.

With our seeded data in place, we explored CRUD operations - the fundamental database interactions. We practiced
creating new records, reading data with various SELECT statements, updating existing information, and safely deleting
records while understanding the implications of foreign key cascades.

The filtering and querying section demonstrated how to find specific information within our dataset using WHERE clauses,
pattern matching, range queries, and logical operators. These skills are essential for extracting meaningful information
from larger databases.

Finally, we examined PostgreSQL's constraint system by testing various data integrity rules against our actual data. We
saw how primary keys, foreign keys, unique constraints, check constraints, and NOT NULL constraints work together to
maintain database reliability and prevent data corruption.

This practical approach, starting with seeded data, provides a realistic foundation for understanding how SQL operations
work with actual database content, preparing you for real-world database development and data analysis tasks.
