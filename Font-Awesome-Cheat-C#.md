Welcome here.
I have this need to use FA across my Xamarin and ASP apps which would save me from downloading images for every little thing. 
I found a site online that extracted codes from `https://fontawesome.com/cheatsheet` directly using Javascript. I tried it but it appears the site has changed. 

I quickly decided to create mine using a C# .Net Console Application and the HTMLAgility Nuget package.
Steps to recreate:
* Visit `https://fontawesome.com/cheatsheet`
* Inspect the source, locate the body, expand it, locate <div class="ph4 ph6-ns pv6 ph0-pr pv0-pr bg-white"> minimize the it, right click, click copy.
* Add an html file to your project and set build to 'copy always' and paste the code into the file.

Here is the source:
