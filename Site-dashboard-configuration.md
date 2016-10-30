## RankOne Site Dashboard
After installing the package and doing a refresh. You'll see a new dashboard has appeared in the content section of your Umbraco backend. 

If you want to use the dashboard view, simply click "Initialize". This will create a new database table with cached seo data from your website.

### Change the dashboard tab name

You can change the tab name of the dashboard, by default it's "RankOne - SEO".

You can change the label by opening the following file "Config/Dashboard.config"
Search for the followin piece of xml and change the **caption** argument.

```xml
<section alias="RankOneSEODashboardSection">
   <areas>
      <area>content</area>
   </areas>
   <tab caption="RankOne - SEO">
      <control showOnce="true" addPanel="true" panelCaption="">
         /App_Plugins/RankOne/dashboards/SiteDashboard.html
      </control>
   </tab>
</section>
```

### Delete the dashboard

If you don't want to use the dashboard in you Umbraco backend, simply open the file "Config/Dashboard.config" and delete the following piece of xml

```xml
<section alias="RankOneSEODashboardSection">
   <areas>
      <area>content</area>
   </areas>
   <tab caption="RankOne - SEO">
      <control showOnce="true" addPanel="true" panelCaption="">
         /App_Plugins/RankOne/dashboards/SiteDashboard.html
      </control>
   </tab>
</section>
```
