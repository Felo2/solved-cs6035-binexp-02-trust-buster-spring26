# solved-cs6035-binexp-02-trust-buster-spring26
**TO GET THIS SOLUTION VISIT:** [[SOLVED] CS6035 binexp 02_trust_buster Spring26](https://www.ankitcodinghub.com/product/cs6035-binexp-02_trust_buster-spring26-solved/)


---

📩 **If you need this solution or have special requests Email:** ankitcoding@gmail.com 
📱 **WhatsApp:** +1 419 877 7882  
📄 **Get a quote instantly using this form:** [Ask Homework Questions](https://www.ankitcodinghub.com/services/ask-homework-questions/)

*We deliver fast, professional, and affordable academic help.*

---

<h2>Description</h2>



<div class="kk-star-ratings kksr-auto kksr-align-center kksr-valign-top" data-payload="{&quot;align&quot;:&quot;center&quot;,&quot;id&quot;:&quot;145131&quot;,&quot;slug&quot;:&quot;default&quot;,&quot;valign&quot;:&quot;top&quot;,&quot;ignore&quot;:&quot;&quot;,&quot;reference&quot;:&quot;auto&quot;,&quot;class&quot;:&quot;&quot;,&quot;count&quot;:&quot;1&quot;,&quot;legendonly&quot;:&quot;&quot;,&quot;readonly&quot;:&quot;&quot;,&quot;score&quot;:&quot;5&quot;,&quot;starsonly&quot;:&quot;&quot;,&quot;best&quot;:&quot;5&quot;,&quot;gap&quot;:&quot;4&quot;,&quot;greet&quot;:&quot;Rate this product&quot;,&quot;legend&quot;:&quot;5\/5 - (1 vote)&quot;,&quot;size&quot;:&quot;24&quot;,&quot;title&quot;:&quot;CS6035 binexp 02_trust_buster  Spring26&quot;,&quot;width&quot;:&quot;138&quot;,&quot;_legend&quot;:&quot;{score}\/{best} - ({count} {votes})&quot;,&quot;font_factor&quot;:&quot;1.25&quot;}">

<div class="kksr-stars">

<div class="kksr-stars-inactive">
            <div class="kksr-star" data-star="1" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="2" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="3" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="4" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="5" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
    </div>

<div class="kksr-stars-active" style="width: 138px;">
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
    </div>
</div>


<div class="kksr-legend" style="font-size: 19.2px;">
            5/5 - (1 vote)    </div>
    </div>
<h2 id="step-e3-exercise-2" class="akch-demoted-h1">Step E.3: Exercise 2</h2>
<h2 id="02_trust_buster-10-pts">02_trust_buster [10 pts]</h2>
<h3 id="resources">Resources</h3>
<ul>
<li>See our&nbsp;<a href="https://youtu.be/1PiOO8Pi8JM">buffer overflow tutorial video</a></li>
</ul>
<h3 id="challenge-instructions">Challenge Instructions</h3>
In this task, you’re initialized as a low-privileged app user. Your goal is to escalate your privileges in the binary towards becoming an admin and getting your flag. This exercise is less of a puzzle and more about recognizing how a variety of different software vulnerabilities can be chained together to get you to your complete exploit.

Here’s our recommendations:

<ul>
<li>You’ll want to understand where and how&nbsp;<code class="language-plaintext highlighter-rouge">/proc/flag</code>&nbsp;is called in the binary. What are the conditions you need to meet in order for this to happen?</li>
<li>Reading over the source code shows that there are 3 tiers of privilege within the app: USER, MODERATOR, and ADMIN. What different kinds of actions can these tiers perform from one another?</li>
<li>Don’t forget that GDB can be used to query the state of anything in memory. You may find it helpful to examine how a user is mapped out (e.g.&nbsp;<strong>x &amp;users[0].role</strong>) or look at a broader swathe of user data (e.g.&nbsp;<strong>x/20x &amp;users[0]</strong>). The binary has you loaded in as a default user with the lowest privileges from the start, so it may be worth examining that user first.</li>
</ul>
<h2 id="step-e4-exercise-3" class="akch-demoted-h1"></h2>
