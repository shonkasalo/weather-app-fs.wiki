# Sovelluksen tiedostorakenne

***
<pre>
|   .gitignore
|   appsettings.Development.json
|   appsettings.json
|   Database.cs
|   Location.cs
|   Program.cs
|   README.md
|   Startup.cs
|   tree.txt
|   WeatherApp.csproj
|   WeatherApp.csproj.user
|   WeatherApp.sln
|   
+---bin|              
|   +---public
|   |       favicon.ico
|   |       index.html
|   |       logo.svg
|   |       logo192.png
|   |       logo512.png
|   |       manifest.json
|   |       robots.txt
|   |       
|   \---src
|       |   App.css
|       |   App.js
|       |   App.test.js
|       |   index.css
|       |   index.js
|       |   serviceWorker.js
|       |   
|       +---assets
|       |   |   canvasjs.min.js
|       |   |   canvasjs.react.js
|       |   |   
|       |   \---images
|       |           001-wind.svg
|       |           002-wind-1.svg
|       |           003-air.svg
|       |           004-rain.svg
|       |           005-water.svg
|       |           006-cloud.svg
|       |           007-beach.svg
|       |           008-sun.svg
|       |           009-sun-1.svg
|       |           010-sunset.svg
|       |           011-ozean.svg
|       |           012-frost.svg
|       |           013-sturm.svg
|       |           logo.svg
|       |           
|       +---components
|       |   |   SiteInfo.js
|       |   |   SiteInfo.module.css
|       |   |   
|       |   +---Logo
|       |   |       Logo.js
|       |   |       Logo.module.css
|       |   |       
|       |   +---Navigation
|       |   |   +---NavigationItems
|       |   |   |   |   NavigationItems.js
|       |   |   |   |   NavigationItems.module.css
|       |   |   |   |   
|       |   |   |   \---NavigationItem
|       |   |   |           NavigationItem.js
|       |   |   |           NavigationItem.module.css
|       |   |   |           
|       |   |   +---SideDrawer
|       |   |   |   |   SideDrawer.js
|       |   |   |   |   SideDrawer.module.css
|       |   |   |   |   
|       |   |   |   \---DrawerToggle
|       |   |   |           DrawerToggle.js
|       |   |   |           DrawerToggle.module.css
|       |   |   |           
|       |   |   \---Toolbar
|       |   |           Toolbar.js
|       |   |           Toolbar.module.css
|       |   |           
|       |   +---UI
|       |   |   +---Backdrop
|       |   |   |       Backdrop.js
|       |   |   |       Backdrop.module.css
|       |   |   |       
|       |   |   +---Button
|       |   |   |       Button.js
|       |   |   |       Button.module.css
|       |   |   |       
|       |   |   +---Input
|       |   |   |       Input.js
|       |   |   |       Input.module.css
|       |   |   |       
|       |   |   +---Modal
|       |   |   |       Modal.js
|       |   |   |       Modal.module.css
|       |   |   |       
|       |   |   +---Spinner
|       |   |   |       Spinner.js
|       |   |   |       Spinner.module.css
|       |   |   |       
|       |   |   \---Tabs
|       |   |           Tabs.js
|       |   |           Tabs.module.css
|       |   |           
|       |   \---Weather
|       |       |   WeatherLine.js
|       |       |   WeatherLine.module.css
|       |       |   
|       |       \---WeatherCard
|       |               WeatherCard.js
|       |               WeatherCard.module.css
|       |               
|       +---containers
|       |   |   SearchHistory.js
|       |   |   SearchHistory.module.css
|       |   |   
|       |   \---WeatherApp
|       |       |   WeatherApp.js
|       |       |   
|       |       +---ResultsContainer
|       |       |       ResultsContainer.js
|       |       |       ResultsContainer.module.css
|       |       |       
|       |       +---SearchBar
|       |       |       SearchBar.js
|       |       |       SearchBar.module.css
|       |       |       
|       |       \---WeatherChart
|       |               WeatherChart.js
|       |               WeatherChart.module.css
|       |               
|       \---hoc
|           +---Auxiliary
|           |       Auxiliary.js
|           |       
|           +---Layout
|           |       Layout.js
|           |       Layout.module.css
|           |       
|           \---withErrorHandler
|                   withErrorHandler.js
|                   
+---Controllers
|       ValuesController.cs
|       
+---obj
|   |   project.assets.json
|   |   WeatherApp.csproj.nuget.cache
|   |   WeatherApp.csproj.nuget.dgspec.json
|   |   WeatherApp.csproj.nuget.g.props
|   |   WeatherApp.csproj.nuget.g.targets
|   |   
|   +---Debug
|   |   +---netcoreapp2.2
|   |   |       WeatherApp.assets.cache
|   |   |       
|   |   \---netcoreapp3.0
|   |       |   WeatherApp.AssemblyInfo.cs
|   |       |   WeatherApp.AssemblyInfoInputs.cache
|   |       |   WeatherApp.assets.cache
|   |       |   WeatherApp.csproj.CopyComplete
|   |       |   WeatherApp.csproj.FileListAbsolute.txt
|   |       |   WeatherApp.csprojAssemblyReference.cache
|   |       |   WeatherApp.dll
|   |       |   WeatherApp.exe
|   |       |   WeatherApp.MvcApplicationPartsAssemblyInfo.cache
|   |       |   WeatherApp.MvcApplicationPartsAssemblyInfo.cs
|   |       |   WeatherApp.pdb
|   |       |   WeatherApp.RazorAssemblyInfo.cache
|   |       |   WeatherApp.RazorAssemblyInfo.cs
|   |       |   WeatherApp.RazorCoreGenerate.cache
|   |       |   WeatherApp.RazorTargetAssemblyInfo.cache
|   |       |   WeatherApp.RazorTargetAssemblyInfo.cs
|   |       |   WeatherApp.TagHelpers.input.cache
|   |       |   WeatherApp.TagHelpers.output.cache
|   |       |   WeatherApp.Views.dll
|   |       |   WeatherApp.Views.pdb
|   |       |   
|   |       +---Razor
|   |       |   \---Pages
|   |       |           Error.cshtml.g.cs
|   |       |           _ViewImports.cshtml.g.cs
|   |       |           
|   |       \---staticwebassets
|   |               WeatherApp.StaticWebAssets.Manifest.cache
|   |               WeatherApp.StaticWebAssets.xml
|   |               
|   \---Release
|       \---netcoreapp3.0
|           |   WeatherApp.AssemblyInfo.cs
|           |   WeatherApp.AssemblyInfoInputs.cache
|           |   WeatherApp.assets.cache
|           |   WeatherApp.csproj.CopyComplete
|           |   WeatherApp.csproj.FileListAbsolute.txt
|           |   WeatherApp.csprojAssemblyReference.cache
|           |   WeatherApp.dll
|           |   WeatherApp.exe
|           |   WeatherApp.MvcApplicationPartsAssemblyInfo.cache
|           |   WeatherApp.MvcApplicationPartsAssemblyInfo.cs
|           |   WeatherApp.pdb
|           |   WeatherApp.RazorAssemblyInfo.cache
|           |   WeatherApp.RazorAssemblyInfo.cs
|           |   WeatherApp.RazorCoreGenerate.cache
|           |   WeatherApp.RazorTargetAssemblyInfo.cache
|           |   WeatherApp.RazorTargetAssemblyInfo.cs
|           |   WeatherApp.TagHelpers.input.cache
|           |   WeatherApp.TagHelpers.output.cache
|           |   WeatherApp.Views.dll
|           |   WeatherApp.Views.pdb
|           |   
|           +---PubTmp
|           |   |   WeatherApp.Parameters.xml
|           |   |   WeatherApp.SourceManifest.xml
|           |   |   
|           |   \---Out
|           |       |   appsettings.Development.json
|           |       |   appsettings.json
|           |       |   BouncyCastle.Crypto.dll
|           |       |   Google.Protobuf.dll
|           |       |   Microsoft.AspNetCore.NodeServices.dll
|           |       |   Microsoft.AspNetCore.SpaServices.dll
|           |       |   Microsoft.AspNetCore.SpaServices.Extensions.dll
|           |       |   MySql.Data.dll
|           |       |   Newtonsoft.Json.dll
|           |       |   Renci.SshNet.dll
|           |       |   SshNet.Security.Cryptography.dll
|           |       |   System.Configuration.ConfigurationManager.dll
|           |       |   System.Resources.Extensions.dll
|           |       |   System.Security.Cryptography.ProtectedData.dll
|           |       |   System.Xml.XPath.XmlDocument.dll
|           |       |   WeatherApp.deps.json
|           |       |   WeatherApp.dll
|           |       |   WeatherApp.exe
|           |       |   WeatherApp.pdb
|           |       |   WeatherApp.runtimeconfig.json
|           |       |   WeatherApp.Views.dll
|           |       |   WeatherApp.Views.pdb
|           |       |   web.config
|           |       |   
|           |       +---ClientApp
|           |       |   \---build
|           |       |       |   asset-manifest.json
|           |       |       |   favicon.ico
|           |       |       |   index.html
|           |       |       |   logo.svg
|           |       |       |   logo192.png
|           |       |       |   logo512.png
|           |       |       |   manifest.json
|           |       |       |   precache-manifest.0e5a4dad7986898a2d70bc7715ca3715.js
|           |       |       |   robots.txt
|           |       |       |   service-worker.js
|           |       |       |   
|           |       |       \---static
|           |       |           +---css
|           |       |           |       main.ef42677a.chunk.css
|           |       |           |       main.ef42677a.chunk.css.map
|           |       |           |       
|           |       |           +---js
|           |       |           |       2.0d07f261.chunk.js
|           |       |           |       2.0d07f261.chunk.js.map
|           |       |           |       main.b405e4da.chunk.js
|           |       |           |       main.b405e4da.chunk.js.map
|           |       |           |       runtime-main.6a36afba.js
|           |       |           |       runtime-main.6a36afba.js.map
|           |       |           |       
|           |       |           \---media
|           |       |                   001-wind.9737c2a4.svg
|           |       |                   003-air.f731ab6a.svg
|           |       |                   004-rain.f7efb53c.svg
|           |       |                   006-cloud.e8470e96.svg
|           |       |                   008-sun.e2884982.svg
|           |       |                   010-sunset.acf77509.svg
|           |       |                   012-frost.8d62d605.svg
|           |       |                   013-sturm.3a751df2.svg
|           |       |                   logo.52915221.svg
|           |       |                   
|           |       \---runtimes
|           |           \---win
|           |               \---lib
|           |                   \---netstandard2.0
|           |                           System.Security.Cryptography.ProtectedData.dll
|           |                           
|           +---Razor
|           |   \---Pages
|           |           Error.cshtml.g.cs
|           |           _ViewImports.cshtml.g.cs
|           |           
|           \---staticwebassets
|                   WeatherApp.StaticWebAssets.Manifest.cache
|                   WeatherApp.StaticWebAssets.xml
|                   
+---Pages
|       Error.cshtml
|       Error.cshtml.cs
|       _ViewImports.cshtml
|       
\---Properties
    |   launchSettings.json
    |   
    \---PublishProfiles
            WeatherApp20191120102521 - Web Deploy.pubxml
            WeatherApp20191120102521 - Web Deploy.pubxml.user
</pre>


***
Sovelluksen backend koostuu pääasiassa seuraavista tiedostoista: Startup.cs, Database.cs, Location.cs, sekä Controlleri ValuesController.cs. Tiedostot esitellään seuraavassa osiossa:

## Startup.cs
Startup sisältää ympäristön vaativia (ja muita haluttuja) määrittelyjä, joilla mahdollistetaan frontendin ja backendin välinen yhteys. Täällä määritellään myös reitti/polku, jota kautta frontend voi kutsua haluttua controlleria.
Esimerkkinä endpointin (yhteyspiste) geneerinen määrittely:
<pre>
            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllerRoute(
                    name: "default",
                    pattern: "{controller}/{action=Index}/{id?}");
            });
</pre>

Oletusreitti perustuu siis määritellyn controllerin/actionin nimeen.

### Database.cs
Database sisältää tietokantayhteyden luomisen. Luokkaan on tehty kaksi metodia. Ensimmäinen metodi on uuden haun lisäämistä varten ja toinen kaikkien etsittyjen kaupunkien näyttämistä varten. Halutessaan tänne voisi lisätä muita metodeja tai lisätä esim. suodatusta jälkimmäiseen metodiin.

Tässä esimerkki uuden haun lisäämisestä:
<pre>
public static string AddNew(string location, string name)
        {
            string connStr = "server=remotemysql.com;user=TrhWMNGI2l;database=TrhWMNGI2l;port=3306;password=kzP8t1xtdX";
            MySqlConnection conn = new MySqlConnection(connStr);
            try
            {
                conn.Open();

                string sql = @"INSERT INTO searches (location, count, name)
                                VALUES('" + location + "', 1, " + "'" + name + @"')
                                ON DUPLICATE KEY UPDATE count = count + 1;";
                MySqlCommand cmd = new MySqlCommand(sql, conn);
                cmd.ExecuteNonQuery();
            }
            catch (Exception ex)
            {
                return ex.ToString();
            }

            conn.Close();
            return "Added new location to database";
        }
</pre>

Tässä käytetään MySQL-tietokannan "ON DUPLICATE KEY" ehtoa hyväksi, jolla voidaan lisätä haetun kaupungin lukumäärää yhdellä, kun kaupunkia haetaan uudestaan.

### Location.cs
Location on luokka yhdelle kaupungille ja se sisältää seuraavat ominaisuudet:
* Nimi
* Hakumäärä

## Controllers

Controller on endpoint frontendin ja backendin välillä, joka sisältää sinne määriteltyjä actioneita, joita voidaan kutsua tarvittaessa.

### ValuesController.cs

Harjoitustyössä käytettyyn controlleriin tehtiin kaksi actionia, Post ja Get. Post-action on uuden haun lisäämistä varten ja Get-action on haettujen kaupunkien hakemista varten. Ne käyttävät nimensä mukaisia Http-metodeja.

***

## Tietokanta

Sovelluksen tietokantana käytetään ilmaista MySQL-tietokantaa, jota hallinnoidaan phpMyAdmin-työkalulla.
Tietokannan rakenne on yksinkertainen:

![tietokanta](https://raw.githubusercontent.com/SamiHonkasalo/weather-app-fs/master/db.JPG)


<table>
<thead>
<tr>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app-fs/wiki/Johdanto">Edellinen Sivu</a></th>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app-fs/wiki/UML-Kaavio">Seuraava Sivu</a></th>
</tr>
</thead>
<table/>


