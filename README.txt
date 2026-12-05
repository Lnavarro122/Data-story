The Year The Ice Caves Returned
Git 337
Luis Navarro
Files:
index
screenshots
images
screenshots

Two Github URLS: https://lnavarro122.github.io/Data-story/
https://github.com/Lnavarro122/Data-story


TestS: 
Viewport: 320,768,1280px passed all tests was able to scroll. Nothing felt crammed.
Keyboard: Tabbed through the page and links successfully. Passed
W3C, w3 Validator: At first I made my whole page clickable because I didn't close <a>. I typos that I need to clean up a lot of. Both tests were successful. I took screenshots. Passed
Zoom: 200% zoom nothing cut off. I saw my structure of my texts hold up well. successful
Source to data spot check: NPS was sourced throughout the page and on the source lists. I didn't have write anything in a caption for an image and that was making things break. I found that I hadn't sourced it correctly then fixed it. Passed
SVG chart: The svg chart wasn't showing the correct colors. I discovered I had two "highlight" elements and cancle one another out. i fixed it and it passed.
Accessibility: The images and the charts were accessible in DevTools. I see captions and text provided on images and charts. Passed.
Images off: Turned images off by renaming my folder temporarily. I took screenshots, an empty box that shows its caption and looks like a placeholder box. I changed it back and it passed.

Repair: Throughout this build I had a lot of repair because I was trying to work quick to turn it in before the deadline.
I ran into issues where I put a capital <P>. Couldn't figure out why my images weren't even. They had different default settings my repair: figure img {
    width: 100%;
    aspect-ratio: 3 /2;
    object-fit: cover;


D6 AI disclosure
I used Claude by Anthropic for idea generation for the data Story
Me: "Idea generate for single page editorial data story. Topics like national parks in Wisconsin, lakes,"
"...The state with no national park": compare Wisconsin's NPS sites to neighboring states (Michigan has Isle Royale, Minnesota has Voyageurs), using visitor counts over time. Data: NPS IRMA visitor use stats.
The Ice Age Trail, mile by mile: a long horizontal "trail strip" chart of the ~1,200-mile route, showing finished vs. connecting-road segments and the counties it passes through. Data: Ice Age Trail Alliance, WI DNR.
When the sea caves freeze: Apostle Islands ice-cave visitor spikes plotted against the years the lake ice was safe enough to open them. Data: NPS, NOAA ice cover.
What I accepted: I accepted the When the caves freeze in Apostle Island option because it focuses on a decline in visitors that I find interesting to learn about.

Sources:
https://www.nps.gov/apis/mainland-caves-winter.htm

https://irma.nps.gov/Stats/SSRSReports/National%20Reports/Annual%20Visitation%20and%20Record%20Year%20by%20Park%20(1904%20-%20Last%20Calendar%20Year)

https://www.nps.gov/apis/learn/management/statistics.htm