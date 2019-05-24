# JSON_OpenWeatherMap
#Discuss syntax of JSON for openweathermap.org 

I wanted to add weather data from openweathermap.org to my blog, www.iheartslovenia.com. Although I'd watched a tutorial on Python and JSON, I wasn't quite sure how to use JSON on my WordPress blog. Hope this helps someone else who is trying to do the same thing.

Step 1: I installed a free plugin, JSON Content Importer. There are Youtube videos (https://www.youtube.com/watch?v=GJGBPvaKZsk) on the syntax, but I want to share my specific code that I used for those who might be trying to add weather data to their WP sites.

Step 2: Get an API key from openweathermap.org. 

Step 3:  This is optional but for me, it was the easiest way to make it pretty. I used the TablePress plugin. With TablePress, you can insert anything in the cells, including code.

Step 4: Select the openweathermap subscription you want and grab the code. You'll see the syntax for the url like this: https://api.openweathermap.org/data/2.5/weather?q=City,Country&units=imperial&APPID=INSERTYOURAPPIDHERE.

Step 5: Paste this into your browser, copy the resulting code and paste it into the JSON Editor Online. The editor helps immensely. With the code, it's hard to see where the object and arrays start and stop.

Step 6: In your WP blog, go to the text view to insert code. Below is code for current weather conditions in Ljubljana.

[jsoncontentimporter url=https://api.openweathermap.org/data/2.5/weather?q=Ljubljana,Slovenia&units=imperial&APPID=YOURAPPIDHERE] {subloop-array:weather:0} {weather.description} {/subloop-array:weather}[/jsoncontentimporter]

So what's going on in this code?
You'll see the beginning and closing tags for the jsoncontent importer. You'll also see the beginning tag includes the url for your open weather data.

!!! NOTE: {} = object and [] = array! With the editor, it's easy to see which is which.

So what does this code between the open and closing tags mean?

{subloop-array:weather:0} {weather.description} {/subloop-array:weather}

Based on the editor, I know that weather is an array nested in an object. I'm saying to loop through the object's array named "weather" and grab the value of the element in the array named "description".

Step 7: Insert the code into the cell in TablePress or directly into your post.