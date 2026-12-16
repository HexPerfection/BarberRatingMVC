<h1 align="center" id="title">BarberRatingMVC</h1>

<p id="description">A Barber Rating Web App that allows barbers to post their shop and user to rate them. The app is built using ASP.NET and allows for an easy way to rate barbers.</p>

  
  
<h2>🧐 Features</h2>

Here're some of the project's best features:

*   Add and Remove Barber Shops
*   User Authentication
*   Add Reviews to Barber Shops
*   Moderation Admin Panel

<h2>🛠️ Installation Steps:</h2>

<p>1. Clone the repository</p>

```
git clone https://github.com/HexPerfection/BarberRatingMVC
```

<p>2. Open the ItKariera.sln</p>

<h2>▶️ Running locally (command line)</h2>

You need the .NET 8 SDK and a MySQL (or MariaDB) server. The connection string in `appsettings.json` expects user `root` with password `password1234` on `localhost`.

```
dotnet tool install --global dotnet-ef --version 8.0.6
dotnet ef database update
dotnet run --launch-profile http
```

Then open http://localhost:5024 and log in with the seeded admin account: username `admin`, password `secret`.

  
  
<h2>💻 Built with</h2>

Technologies used in the project:

*   C#
*   ASP.NET
*   MySQL
*   MVC
