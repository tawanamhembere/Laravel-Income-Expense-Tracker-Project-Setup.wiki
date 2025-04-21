Welcome to the Laravel Income & Expense Tracker Project Setup wiki!

# Laravel Income & Expense Tracker Project Setup

This guide will walk you through creating a structured Laravel project for tracking income and expenses with all the requested features. Let's break this down into manageable steps.

## 1. Project Initialization

First, create a new Laravel project:

```bash
composer create-project laravel/laravel income-expense-tracker
cd income-expense-tracker
```

## 2. Database Setup

Configure your `.env` file with your MySQL database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=income_expense_tracker
DB_USERNAME=root
DB_PASSWORD=
```

## 3. Authentication Scaffolding

Install Laravel Breeze for authentication (we will use Blade templates):

```bash
composer require laravel/breeze --dev
php artisan breeze:install blade
php artisan migrate
npm install && npm run dev
```

## 4. Database Schema Design

Create migrations for the required tables:

### Users (already exists from Breeze)

### Roles and Permissions

```bash
php artisan make:migration create_roles_table
php artisan make:migration create_permissions_table
php artisan make:migration create_role_user_pivot_table
php artisan make:migration create_permission_role_pivot_table
```

### Categories

```bash
php artisan make:migration create_categories_table
```

### Transactions

```bash
php artisan make:migration create_transactions_table
php artisan make:migration create_commissions_table
```

Here's an example of how these migrations should look:

```php
// create_roles_table migration
Schema::create('roles', function (Blueprint $table) {
    $table->id();
    $table->string('name')->unique();
    $table->string('description')->nullable();
    $table->timestamps();
});

// create_permissions_table migration
Schema::create('permissions', function (Blueprint $table) {
    $table->id();
    $table->string('name')->unique();
    $table->string('description')->nullable();
    $table->timestamps();
});

// create_role_user_pivot_table migration
Schema::create('role_user', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->foreignId('role_id')->constrained()->cascadeOnDelete();
    $table->primary(['user_id', 'role_id']);
});

// create_permission_role_pivot_table migration
Schema::create('permission_role', function (Blueprint $table) {
    $table->foreignId('role_id')->constrained()->cascadeOnDelete();
    $table->foreignId('permission_id')->constrained()->cascadeOnDelete();
    $table->primary(['role_id', 'permission_id']);
});

// create_categories_table migration
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->enum('type', ['income', 'expense']);
    $table->foreignId('parent_id')->nullable()->constrained('categories')->cascadeOnDelete();
    $table->timestamps();
});

// create_transactions_table migration
Schema::create('transactions', function (Blueprint $table) {
    $table->id();
    $table->date('transaction_date');
    $table->string('description');
    $table->decimal('amount', 10, 2);
    $table->enum('type', ['income', 'expense']);
    $table->foreignId('category_id')->constrained()->cascadeOnDelete();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->timestamps();
});

// create_commissions_table migration
Schema::create('commissions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('transaction_id')->constrained()->cascadeOnDelete();
    $table->decimal('rate', 5, 2);
    $table->decimal('amount', 10, 2);
    $table->string('description')->nullable();
    $table->timestamps();
});
```

Run the migrations:

```bash
php artisan migrate
```

## 5. Model Creation

Create models and define their relationships:

```bash
php artisan make:model Role -m
php artisan make:model Permission -m
php artisan make:model Category -m
php artisan make:model Transaction -m
php artisan make:model Commission -m
```

Here are the relationships for the models:

```php
// User.php
public function roles()
{
    return $this->belongsToMany(Role::class);
}

public function transactions()
{
    return $this->hasMany(Transaction::class);
}

// Role.php
public function users()
{
    return $this->belongsToMany(User::class);
}

public function permissions()
{
    return $this->belongsToMany(Permission::class);
}

// Permission.php
public function roles()
{
    return $this->belongsToMany(Role::class);
}

// Category.php
public function parent()
{
    return $this->belongsTo(Category::class, 'parent_id');
}

public function children()
{
    return $this->hasMany(Category::class, 'parent_id');
}

public function transactions()
{
    return $this->hasMany(Transaction::class);
}

// Transaction.php
public function user()
{
    return $this->belongsTo(User::class);
}

public function category()
{
    return $this->belongsTo(Category::class);
}

public function commissions()
{
    return $this->hasMany(Commission::class);
}

// Commission.php
public function transaction()
{
    return $this->belongsTo(Transaction::class);
}
```

This concludes the initial setup for the Laravel Income & Expense Tracker project. Be sure to follow each step carefully to ensure proper configuration and functionality.