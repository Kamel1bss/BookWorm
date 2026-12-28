# BookWorm

An ASP.NET Core MVC bookstore where customers browse books, add copies to a cart and review an order. Try increasing a single title from 50 copies to 51. The price changes for **every copy** in the line.

## The 51st copy

Sign in with a local customer account. Open a book’s details, add 50 copies to an empty cart, then press **+** once. Compare the cart total with the order summary. Stop before placing the order.

These examples use a fictional book with unit prices of $20, $18 and $15.

| Copies | Price field used | Line total |
| ---: | --- | ---: |
| 50 | `Price` | $1,000 |
| 51 | `Price50` | $918 |
| 100 | `Price50` | $1,800 |
| 101 | `Price100` | $1,515 |

[CartController](BookWormWeb/Areas/Customer/Controllers/CartController.cs) increments the count, saves through the [unit of work](BookWorm.DataAccess/Repository/UnitOfWork.cs) and redirects to the cart. Rebuilding the cart recalculates the price from the new count. The [cart row](BookWormWeb/Areas/Customer/Views/Cart/Index.cshtml) prints the product’s base price even when the total uses a discount.

Submitting the summary copies the calculated price and quantity into order details. Orders for individual customers go through Stripe Checkout. Company orders can defer payment. The [admin order controller](BookWormWeb/Areas/Admin/Controllers/OrderController.cs) handles processing, shipping and cancellation.

## Local setup

Use the .NET 10 SDK, `dotnet-ef` 10 and a disposable SQL Server database. The web project starts the app and the data access project holds its EF Core migrations. These PowerShell commands assume SQL Server Express LocalDB on Windows. Run them at the repository root.

```powershell
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=BookWormDemo;Integrated Security=True;TrustServerCertificate=True'
dotnet build BookWormWeb/BookWormWeb.csproj
dotnet ef database update --project BookWorm.DataAccess --startup-project BookWormWeb
dotnet run --project BookWormWeb/BookWormWeb.csproj --launch-profile http
```

Open [the local catalog](http://localhost:5009/) and check that book details load. Use ASP.NET Core Identity with a disposable customer account for the cart exercise. The email sender completes locally without delivering mail.

The cart walkthrough needs no external sign-in or payment. For separate integration work, use a test application for Facebook and Stripe test mode only, with `Stripe__SecretKey` in local configuration. Check the checkout return URLs against your local launch profile first.
