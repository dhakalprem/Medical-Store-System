## 💊 Medical Store System – Windows Forms Desktop Application with C# 

A Medical Store System is a desktop software used to manage medicines, sales, customers, and inventory in a pharmacy or medical shop.

It is built using:

C#

Windows Forms

.NET

SQL Server

The system helps pharmacists track medicine stock, handle billing, and manage suppliers.

## 1️⃣ Purpose of Medical Store System

The system manages:

Medicine inventory

Medicine sales (billing)

Supplier information

Customer records

Expiry date tracking

Example sale:

Medicine: Paracetamol
Quantity: 2
Price: ₹50
Total: ₹100

## 2️⃣ Main Modules of the System

1. Medicine Management

Stores all medicine details.

Fields:

Medicine ID
Medicine Name
Category
Price
Stock Quantity
Expiry Date

Example:

Medicine: Crocin
Price: ₹30
Stock: 100
Expiry: 12/2027

2. Supplier Management

Stores supplier information.

Fields:

Supplier ID
Supplier Name
Phone
Address

Example:

Supplier: ABC Pharma
Phone: 9876543210


3. Customer Management

Stores customer details.

Fields:

Customer ID
Name
Phone
Address

4. Billing / Sales Module

Creates bills when medicines are sold.

Example bill:

Customer: Rahul
Medicine: Paracetamol
Qty: 3
Price: ₹20
Total: ₹60

5. Stock Management

Tracks medicine stock.

Example:

Crocin Stock = 50
Dolo Stock = 80

System reduces stock automatically after sales.

6. Expiry Management

Shows medicines that will expire soon.

Example:

Medicine: Vitamin C
Expiry Date: 05/2026

## 3️⃣ System Architecture

The application uses 3-layer architecture.

Presentation Layer (Windows Forms UI)
        ↓
Business Logic Layer (C#)
        ↓
Data Access Layer (ADO.NET)
        ↓
Database (SQL Server)

## 4️⃣ Project Structure

Example project folders:

MedicalStoreSystem

│
├── Forms
│   ├── LoginForm.cs
│   ├── MedicineForm.cs
│   ├── SupplierForm.cs
│   ├── CustomerForm.cs
│   ├── BillingForm.cs
│
├── Models
│   ├── Medicine.cs
│   ├── Supplier.cs
│   ├── Customer.cs
│   └── Sale.cs
│
├── Database
│   └── DBConnection.cs
│
└── Program.cs

## 5️⃣ Database Design

Medicines Table

Medicines
------------
MedicineId
Name
Category
Price
Quantity
ExpiryDate
SupplierId

Suppliers Table

Suppliers
------------
SupplierId
Name
Phone
Address

Customers Table

Customers
------------
CustomerId
Name
Phone
Address

Sales Table

Sales
--------
SaleId
CustomerId
Date
TotalAmount
SaleDetails Table
SaleDetails
------------
SaleDetailId
SaleId
MedicineId
Quantity
Price

## 6️⃣ ER Diagram

Suppliers
    |
    | (1)
    |
    |------< Medicines

Customers
    |
    | (1)
    |
    |------< Sales

Sales
    |
    | (1)
    |
    |------< SaleDetails
             |
             |
             Medicines

## 7️⃣ Example Database Connection Code

Example connection using C# ADO.NET:

using System.Data.SqlClient;

string connectionString =
"Server=localhost;Database=MedicalDB;Trusted_Connection=True;";

SqlConnection con = new SqlConnection(connectionString);

con.Open();

MessageBox.Show("Database Connected");

con.Close();

## 8️⃣ Insert Medicine Example

string query = "INSERT INTO Medicines(Name,Price,Quantity) VALUES(@name,@price,@qty)";

SqlCommand cmd = new SqlCommand(query, con);

cmd.Parameters.AddWithValue("@name", txtName.Text);
cmd.Parameters.AddWithValue("@price", txtPrice.Text);
cmd.Parameters.AddWithValue("@qty", txtQuantity.Text);

con.Open();
cmd.ExecuteNonQuery();
con.Close();

## 9️⃣ Display Medicine List

string query = "SELECT * FROM Medicines";

SqlCommand cmd = new SqlCommand(query, con);

con.Open();

SqlDataReader reader = cmd.ExecuteReader();

while(reader.Read())
{
    Console.WriteLine(reader["Name"]);
}

con.Close();


## 🔟 Example Workflow

Admin logs in
      ↓
Add medicines and suppliers
      ↓
Update stock
      ↓
Customer buys medicine
      ↓
Billing system generates invoice
      ↓
Stock automatically updated

## 1️⃣1️⃣ System Features

✔ Medicine inventory management
✔ Billing system
✔ Supplier management
✔ Customer management
✔ Expiry tracking
✔ Sales reports

## 1️⃣2️⃣ Real-World Usage

Medical Store Systems are used in:

Pharmacy shops

Hospitals

Medical distributors

Drug stores

## ✅ In simple words

A Medical Store System built with C# Windows Forms is a desktop pharmacy management application used to manage medicines, stock, suppliers, and billing using a SQL Server database.