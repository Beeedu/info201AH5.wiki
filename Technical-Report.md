# Climate Change Status by Nation  
## Project: Emerald gate    
Brandon Lynch  
Jacqueline Jia  
Jason Weng  

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

**1.0 Introduction**  

- Problem Situation: Our group is focusing on a global environmental issue, and it involves physical, social, and cultural sites. Some countries might not have the stability or the resources to commit to cleaner forms of energy, and comparing countries based solely off of energy would be blind to these other factors, and thus a potentially unfair representation of those countries. People viewing this data could lead to the formation of opinions of countries based on their energy data and could affect the lives of people in those countries by having their reputation changed. Under our problem situation, there could be many direct and indirect stakeholders. For example, the policy-makers of countries could be the direct stakeholder and citizens are the indirect stakeholders. Our team wants to create a new website to present direct visualization-based data to the audience and evoke the action of environmental protection. 

 - What is the problem: Climate change has been an increasingly imminent issue over time. All over the world, ice caps are melting, sea levels are rising, the weather is becoming more extreme, floods and droughts are more common, and more. All of these changes are a consequence of the Earth's global average temperature increasing, which is due to our rapidly changing atmosphere. To reverse this change in the atmosphere, drastic changes in nations' carbon emissions must take place.

 - Why does it matter: We all live on this planet, and the changes in the Earth's climate has ramifications on the world as a whole. Rising sea levels endanger countries' coastlines, increased carbon levels in the atmosphere also affects marine life and food availability, and with how connected the world is, a crisis in one country will have ramifications on many locations.

 - How will it be addressed: We will compare countries based on their change over time of the types of energy they are using and by their total emissions per capita. This will shed some light on whether certain countries have been improving or regressing over time with regard to their effect on climate change.

**2.0 Research questions**  
 - Question 1: What are the rankings of countries by the most decrease in emissions per capita over time?
 - Question 2: What are the rankings of countries by the emissions per capita in a particular year?

**3.0 The data set**  

[CO2 emissions by nation](https://datahub.io/core/co2-fossil-by-nation#resource-co2-fossil-by-nation_zip) Includes data from 1751-2014 of a list of countries. Includes total fossil fuel emissions per year of each country and the makeup of those totals, ranging from as far as 1751-2014. 10 attributes, 200+ observations. Each observation represents the fossil fuel CO2 emissions of a country in a certain year from 1751 to 2014. Data comes from the Carbon Dioxide Information Analysis Center (CDIAC). [Original csv](http://cdiac.ornl.gov/ftp/ndp030/CSV-FILES/nation.1751_2014.csv). The data was prepared by the datahub.io project.

**4.0 Information visualizations**  

The data set is fortunately already well organized for our purposes (columns for country name, year, and CO2 emissions per capita already exist, as seen in appendix 1), allowing us to easily create line plots of countries' CO2 emissions per capita over time without much significant data wrangling. In this case, N/A values simply will not show up on the line plot. This visualization is very helpful to answer the research question regarding the countries with the most decrease in emissions per capita, since we can view multiple countries on the plot and compare their changes over time. The map required more cleaning of the data set, involving inspecting and recoding some country names to match the names of a world map shape data set, and joining those two sets (for example, recoding "United States of America" to "USA", or "Republic of Korea" to "South Korea"). Unfortunately, since the data goes back over 200 years, there exists data for countries whose borders do not exist today (such as Yugoslavia and USSR). The only way to include this data on the world map while still being accurate and representative is to have a variety of world map boundaries depending on the year, which was too complex a solution for the scope of this assignment. As such, these observations were omitted when creating the map visualization, so that only data from currently existing countries is shown. N/A values will appear a neutral color on the map. The map is helpful in answering the question regarding comparing the emissions per capita of all countries in a particular year, since we can see all the countries neatly in the same visual and compare their emissions with a color value.

**5.0 Technical description of Shiny application**  

Our data is from a .csv file, and we used a variety of libraries, primarily dplyr, ggplot, and leaflet, in order to shape and visualize our data. We had an analysis.R file to reshape data, a my_ui.R file for the Shiny app UI, a my_server.R file for the server commands and plotting, and an app.R file that uses the UI and server files to run a Shiny app. Information for the text on the shiny app is included by markdown files. The analysis shown through the app will answer questions regarding the relationship of the carbon emissions of various nations with each other, with time, and with geographical location. For the line plot, the user is able to choose a range of years to look at and choose which countries to view. For the world map, the user is able to select the year from which the map's data will show.

**6.0 Conclusion**  

Our project fully represents the CO2 emissions among various countries from 1751 to 2014 and displays interactive visualizations to our audience to demonstrate the emission trend of different countries. The strength we have is that we combine the CO2 emissions per capita, year, and nation to show the detail of emission per person per year instead of showing the whole country emission. The data would be fairer for the countries that have a larger population. By going through the dataset we have, the unity of nations may be one of the possible weaknesses. The time range of the data is pretty long, and during this period, some of the countries split apart and form to new countries, and changing national borders also brings uncertain to our project, so it is hard for the data to be consistency and unity. All of our group members learn many things by doing this project, and to sum up, the main lesson that we learned is the complete flow path of creating a project. Beginning with brainstorming ideas, finding relevant databases, cleaning and wrangling them, coding and then, presenting data in an interacting way to the audience. We might keep working on our project and revise a new version in the future if we have time. 

**References**  

[1] Roser, Max. “Economic Growth.” Our World in Data, 24 Nov. 2013, https://ourworldindata.org/economic-growth.

[2] October 31, 2019, et al. “How Each Country's Share of Global CO2 Emissions Changes over Time.” The European Sting - Critical News & Insights on European Politics, Economy, Foreign Affairs, Business & Technology - Europeansting.com, 14 Jan. 2019, https://europeansting.com/2019/01/14/how-each-countrys-share-of-global-co2-emissions-changes-over-time/.

[3] https://www.sharpsightlabs.com/blog/map-talent-competitiveness/

**Appendix 1: Data Dictionary**  

| Variable Name | Description | Data Type |
| :----------- | :-----------: | :----------- |
| Nation | The name of each country | Nominal(Categorical) |
| CO2 emissions per capita | Carbon dioxide gas emissions per people in each country | Ratio(Continuous) |
| Year | The number of each year from 1751 to 2014 | Interval(Continuous) |


**Appendix 2: Reflections**  

 - Brandon: I learned that a lot of the work in analyzing data comes from the cleaning and reshaping of the data set, and the sometimes surprisingly tricky choices required when cleaning it. For example, while creating the map visualization, I inspected our data and found that while the map has modern borders, our data includes observations as far back as 1751, so some of the observations are for countries whose borders do not exist today. Specifically, there is data for the USSR, but also the Russian Federation, Ukraine, and other currently sovereign nations that used to make up the USSR. While ignoring data felt like a bad choice for the continuity of data over time, including data for the USSR and keeping it accurate and representative would mean a very complicated solution and possibly having multiple sets of nation borders ready to use. Given the scope of this project, omitting data from powers that no longer exist was the best option. In cases like this especially, wrangling data required me to work as a thinker and innovator in addition to just a coder.

 - Jacqueline: I learned a lot from this project. Due to in charging of the major part of writing, I have a better understanding of how to develop a meaningful research question and how to find relevant data set to develop the research question. Our project is focusing on globally CO2 emissions each year and we want to figure out which country did a good job of cutting CO2 emissions. It takes a while for us to find a correlated and useful dataset to develop this project because the data does not contain everything that we want, such as, years, nations, and CO2 emissions per capita. It is also an obstacle to clean and sort the data and create a shiny application. I learned to create a table in r markdown format by searching sources online, and I feel fun to learn new things, even it is a really easy task. Also, by looking over the envisioning cards, I gain a deeper thought of the connection between people and technology. It is always better to think more and deep before you publish the work. 

 - Jason: In this project, I learned how to make tables, maps, graphs, etc as virtualization to present our data with R, also on how to use these visualizations with shiny. I found frustrating with shiny which is something that I still need to learn and work on more. Others like confusion on some coding errors that I don’t know what is wrong with the code and I can’t solve it. These just make me frustrated with what I am solving code. In the future, I would like to master all the skills before working on the project. This way I don’t have to always look up online and in the book when I am writing code which will disrupt my thinking and thoughts on the code. This project helps me become a better coder and thinker on how to solve the code and make the code prettier for people to read and understand.

**Appendix 3: Use of Envisioning Cards**  

By reading the definition and introduction of direct and indirect stakeholders envisioning cards, we have a better understanding of the meaning of direct and indirect stakeholders, and it leads to deeper thinking of our users. By reading the political realities card, we went back and reconsider our dataset. The dataset we used includes the nation's data from a long time ago, but some of the countries separated and form new countries, and it is difficult for us to sort them, so it could be counted as the weakness of our data.  