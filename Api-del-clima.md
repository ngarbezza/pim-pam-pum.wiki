Estamos utilizando la siguiente librería: https://github.com/manzhikov/yahoo_weather

Ejemplo de respuesta:

```json
{
  "title"=>"Yahoo! Weather - Wilde, AR",
  "link"=>"http://us.rd.yahoo.com/dailynews/rss/weather/Wilde__AR/*http://weather.yahoo.com/forecast/ARBA1876_f.html",
  "description"=>"Yahoo! Weather for Wilde, AR",
  "language"=>"en-us",
  "lastBuildDate"=>"Sat, 07 Nov 2015 6:00 pm ART",
  "ttl"=>"60",
  "location"=>{
    "city"=>"Wilde",
    "country"=>"Argentina",
    "region"=>"BA"
  },
  "units"=> {
    "distance"=>"mi",
    "pressure"=>"in",
    "speed"=>"mph",
    "temperature"=>"F"
  },
  "wind"=>{
    "chill"=>"75",
    "direction"=>"110",
    "speed"=>"14"
  },
  "atmosphere"=>{
    "humidity"=>"41",
    "pressure"=>"29.97",
    "rising"=>"0",
    "visibility"=>"6.21"
  },
  "astronomy"=>{
    "sunrise"=>"5:46 am",
    "sunset"=>"7:27 pm"
  },
  "image"=>{
    "title"=>"Yahoo! Weather",
    "width"=>"142",
    "height"=>"18",
    "link"=>"http://weather.yahoo.com",
    "url"=>"http://l.yimg.com/a/i/brand/purplelogo//uh/us/news-wea.gif"
  },
  "item"=>{
    "title"=>"Conditions for Wilde, AR at 6:00 pm ART",
    "lat"=>"-34.71",
    "long"=>"-58.32",
    "link"=>"http://us.rd.yahoo.com/dailynews/rss/weather/Wilde__AR/*http://weather.yahoo.com/forecast/ARBA1876_f.html",
    "pubDate"=>"Sat, 07 Nov 2015 6:00 pm ART",
    "condition"=>{
      "code"=>"30",
      "date"=>"Sat, 07 Nov 2015 6:00 pm ART",
      "temp"=>"75",
      "text"=>"Partly Cloudy"
    },
    "description"=>"\n<img src=\"http://l.yimg.com/a/i/us/we/52/30.gif\"/><br />\n<b>Current Conditions:</b><br />\nPartly Cloudy, 75 F<BR />\n<BR /><b>Forecast:</b><BR />\nSat - Mostly Clear. High: 80 Low: 62<br />\nSun - Sunny. High: 83 Low: 63<br />\nMon - Partly Cloudy. High: 83 Low: 62<br />\nTue - Partly Cloudy. High: 83 Low: 55<br />\nWed - Sunny. High: 79 Low: 57<br />\n<br />\n<a href=\"http://us.rd.yahoo.com/dailynews/rss/weather/Wilde__AR/*http://weather.yahoo.com/forecast/ARBA1876_f.html\">Full Forecast at Yahoo! Weather</a><BR/><BR/>\n(provided by <a href=\"http://www.weather.com\" >The Weather Channel</a>)<br/>\n",
    "forecast"=>[{"code"=>"33", "date"=>"7 Nov 2015", "day"=>"Sat", "high"=>"80", "low"=>"62", "text"=>"Mostly Clear"}, {"code"=>"32", "date"=>"8 Nov 2015", "day"=>"Sun", "high"=>"83", "low"=>"63", "text"=>"Sunny"}, {"code"=>"30", "date"=>"9 Nov 2015", "day"=>"Mon", "high"=>"83", "low"=>"62", "text"=>"Partly Cloudy"}, {"code"=>"30", "date"=>"10 Nov 2015", "day"=>"Tue", "high"=>"83", "low"=>"55", "text"=>"Partly Cloudy"}, {"code"=>"32", "date"=>"11 Nov 2015", "day"=>"Wed", "high"=>"79", "low"=>"57", "text"=>"Sunny"}], "guid"=>{"isPermaLink"=>"false", "content"=>"ARBA1876_2015_11_11_7_00_ART"}}}
```