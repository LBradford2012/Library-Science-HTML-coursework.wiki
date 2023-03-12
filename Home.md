Welcome to the Library-Science-HTML-coursework wiki!
<!DOCTYPE html>
<link rel="stylesheet" type="text/css" href="stylesheet.css">
<html>

<head>
<body>
<div class="row">
  <div class="column side">
<div class="header">
  <h1>Lynn Bradford</h1>
 
</div>

<div class="topnav">
  <a href="index2.html">My Homepage</a>
  <a href="about.html">About </a>
  <a href="labs.html">My Labs</a>
  <a href="HighlightsofGSLISwork.html">Highlights of GSLIS Work</a>
  <a href="ReflectionandFuturePlans.html" >Reflections and Future Plans</a>
</div>

<br> </br>
<br> </br>

</head>

<div onmouseover=test.color='red'" >

<h2 id="demo3" onmouseover='document.getElementById("demo3").style.color = "red";' > Homepage </span> </h2>
  
</div>
<br>

<p> Overview of My Project</p>
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>
<h2> Final Project </h2>
<p> The final project was to create this website. For Javascript programs, I added a function to make an accordian folder to the "Highlights of GSLIS" work page. I added another function to the top of the "Highlights of GSLIS" page to suggest a random section on that page.   </p>
<p> For the labs page, I needed to remove css links, body, html, header information to make the webpage function correctly. </p>
<p> For addition images, I added pictures to the "Highlights of GSLIS" work page within the accordian folder. To make the webpages, I first made a single webpage using previous labs with a navbar, css link, and div tags. Then, I copied and pasted the generic webpage into four other html files. Next, I added content, such as the labs. Then, I used HTML formatting and Javascript to make the webpages work correctly. I initially wanted to put the labs in quotes, but the html won't allow most elements to be put in quotes. </p>  
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>
<h3> About </h3>
<p> This page is about the website creator, Lynn Bradford. This includes two pictures of me as well as two pictures related to topics discussed on the webpage. I have listed hobbies, topics I've learned about, and my skills. </p> 
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>
<h3> Labs </h3>
<p> In order to make the webpage work correctly, I needed to remove some tags, but I left as many tags as I could without breaking the page. I made notes about differences between the labs in areas where significant tags were missing. </p> 
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>
<h3> Highlights of GSLIS Work </h3>
<p> Because assignments are long and some won't render correctly in HTML, I choose three to represent coursework and added additional assignments as links. Javascript features included on this website include a suggestion button and accordion buttons. I used the w3schools "How TO - Collapsibles/Accordion" to create the accordion button. The suggestion button is similar to the script we used in lab 6 to create a button. The three main assignments include a lesson plan, a proposed budget, and a comparison between "Controlled Vocabulary and Natural Language Searches." The additional links that are chose include a newsletter, two libguides, an excel spreadsheet, a tween program design, and an ethics' discussion about banned books. </p>
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>
<h3> Reflection and Future Plans </h3>
<p> I broke up the reflection by week to make it easier to read. In this class, I learned about several coding resources. I also learned how to create and format my own html pages. In the future, I plan to use these skills to update library websites or teach coding classes. </p> 
<svg alt=" blue rectangle to separate topics" width="400" height="100">
  <rect width="1000" height="10" style="fill:rgb(0,0,255)" />
</svg>

<div>
  <p> Click the button for the webpage creator's name. </p>
</div>
<p id="demo2" onclick "namech()" > <p>
<script >
function colorch()
{

document.getElementById("demo3").style.color = "red"; }
const person = {firstPage: "Home", lastPage: "Page"};

function namech()
{
document.getElementById("demo2").innerHTML = person;
document.getElementById("demo2").innerHTML = person["firstPage"]+ " " + person["lastPage"]; 
return person;

}
document.getElementById("demo2").innerHTML = namech();
</script>
<button type="button" onclick=namech() >What page is this?</button>

<p id="demo2"></p>

<script>
function toCelsius(f) {
  return (5/9) * (f-32);
}
document.getElementById("demo2").innerHTML = " ";
</script>

<a href="https://studio.code.org/projects/applab/cx43OccWIX41DsANK-cttvSK42tL6ZiajyTCS78YPho">My App</a>
 
 


<h2> Sources </h2>
<ul>
 <li> Ding, W., Lin, X., & Zarro, M. (2017). Information architecture: The design and integration of 
information spaces (2nd ed.). Morgan & Claypool</li>
 <li> w3schools. (n.d.). HTML Tutorial. w3schools. Retrieved December 16, 2022, from 
     https://www.w3schools.com/html/default.asp  </li>
	 <li> w3schools. (n.d.). CSS Tutorial. w3schools. Retrieved December 16, 2022, from 
     https://www.w3schools.com/css/default.asp  </li>
	  <li> w3schools. (n.d.). Javascript Tutorial. w3schools. Retrieved December 16, 2022, from 
     https://www.w3schools.com/javascript/default.asp  </li>
	 
	 </ul>
  </div> 
</div>


<div class="footer">
 
  <p>Contact me at lynn_bradford@uri.edu</p>
</div>



</body>
</html>