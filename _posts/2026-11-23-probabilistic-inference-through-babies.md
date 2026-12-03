---
layout: post
title: Probabilistic Inference through Babies
date: 2026-11-23
description: >
  Babies explain probabalistic inference.
tags: [probability, inference, quantum error correction]
hide_description: true
---

<!--
  Styles for the boxes, bars and figures on this page live in
  _sass/my-inline.scss under "Blog post components".
  Coloured maths: each coloured piece is its own inline formula wrapped in a
  coloured span. MathJax colour commands are avoided on purpose: this site's
  MathJax (3.1.2) loads an extension for them mid-page, which garbles or
  duplicates the maths.
-->

<figure class="post-hero">
  <img src="{{ '/assets/img/prob_inference/powerpuff_girls.jpg' | relative_url }}" alt="Blossom, Buttercup and Bubbles" width="576" height="324">
  <div class="tri-rule" aria-hidden="true"><span class="bg-blossom"></span><span class="bg-buttercup"></span><span class="bg-bubbles"></span></div>
</figure>

Suppose you have done time travel, and you are now a baby again (I will assume you were an intelligent one, which I believe everyone is). One day, a beautiful Sunday, you (let's call you <span class="c-blossom">Blossom</span>) are having a playdate with your 2 friends, <span class="c-buttercup">Buttercup</span> and <span class="c-bubbles">Bubbles</span> (your fellow Powerpuff Girls), and all of you are coloring on one notebook. Your friends are also the same age as you. All of you are using the same color crayon (red) to color a notebook. Suddenly you feel the urge to pee (with poo), and you are also brave enough to not tell mom and go to the bathroom to relieve yourself. When you come back you see all shapes on your page rather than colored characters. Both your friends tell that the other one did it and not them. Now being the intelligent baby you are, you somehow know that only one of them drew all these shapes (we will come back to other versions later). With all the past information now that you have of your friends, What you are going to do now is to infer which one of your friends ruined your page, hence this process is called inference. Since you are going to use probabilities to figure out who did it, this field is called **probabilistic inference**.

## <span class="sec-num">1.</span> Likelihood

Now we have assumed that you were more intelligent than all of them, so you know something about their writing patterns. What you know is that <span class="c-buttercup">Buttercup</span> generally draws a shape like the letter "c", and <span class="c-bubbles">Bubbles</span> generally draws a shape like the letter "s" (they are very small, they have just learned to draw s). So now you have four pieces of information. For example, $$p(\text{“c”} \mid \text{Buttercup})$$ means the probability that the shape is a "c" given that Buttercup drew it, and $$p(\text{“s”} \mid \text{Bubbles})$$ means the probability that the shape is an "s" given that Bubbles drew it. Now we have four pieces of information below that are called **_Likelihoods_**:

<div class="box-eq">
<div class="eq-grid eq-grid--pairs">
  <span class="c-buttercup">\(p(\text{“c”} \mid \text{Buttercup}),\)</span>
  <span class="c-buttercup">\(p(\text{“s”} \mid \text{Buttercup})\)</span>
  <span class="c-bubbles">\(p(\text{“c”} \mid \text{Bubbles}),\)</span>
  <span class="c-bubbles">\(p(\text{“s”} \mid \text{Bubbles})\)</span>
</div>
</div>

Now since we said generally and not always, that means even Buttercup can slip once in a blue moon and draw a different curve (nobody is perfect, not even a baby), so instead of saying she always draws "c", let us just put some numbers on how much each of them draws each shape, we can arrange all the information in a table for easier visual understanding, something like this:

<div class="lik-table-wrap">
<table class="lik-table">
  <thead>
    <tr><th></th><th class="c-blossom">“c”</th><th class="c-blossom">“s”</th></tr>
  </thead>
  <tbody>
    <tr><th class="c-buttercup">Buttercup</th><td class="hi-buttercup">0.8</td><td>0.2</td></tr>
    <tr><th class="c-bubbles">Bubbles</th><td>0.2</td><td class="hi-bubbles">0.8</td></tr>
  </tbody>
</table>
</div>

<div class="hbars" role="img" aria-label="Buttercup draws c 80% of the time and s 20%; Bubbles draws c 20% and s 80%.">
  <div class="hbar-row">
    <span class="hbar-name c-buttercup">Buttercup</span>
    <div class="hbar-track">
      <span class="seg bg-buttercup" style="width:80%">80% “c”</span><span class="seg soft-buttercup" style="width:20%">20%</span>
    </div>
  </div>
  <div class="hbar-row">
    <span class="hbar-name c-bubbles">Bubbles</span>
    <div class="hbar-track">
      <span class="seg soft-bubbles" style="width:20%">20%</span><span class="seg bg-bubbles" style="width:80%">80% “s”</span>
    </div>
  </div>
</div>

In vague words, this means that if buttercup draws 100 times, 80 times will be a "c". This Likelihood is basically an estimate of what a baby is going to draw if she is going to draw something.

## <span class="sec-num">2.</span> Prior Probability

But just knowing the handwriting is not enough to blame someone, you also know from before what kind of kids they are. Buttercup is a little tough one who breaks things just for fun, and Bubbles is a sweet innocent angel who has basically never done anything bad in her whole life. So even before looking at the page, in your heart you already feel something like this:

<div class="box-eq">
<div class="eq-line">
  <span class="eq-nowrap"><span class="c-buttercup">\(p(\text{Buttercup}) = 0.7\)</span>,</span>
  <span class="eq-nowrap c-bubbles">\(p(\text{Bubbles}) = 0.3\)</span>
</div>
</div>

<div class="pbar" role="img" aria-label="Prior: Buttercup 70%, Bubbles 30%">
  <div class="pbar-track">
    <span class="seg bg-buttercup" style="width:70%">70%</span><span class="seg bg-bubbles" style="width:30%">30%</span>
  </div>
  <div class="pbar-legend"><span class="c-buttercup">Buttercup</span><span class="c-bubbles">Bubbles</span></div>
</div>

This feeling you have before seeing any proof is called the **<span class="c-prior">Prior Probability</span>**, and you can already see that right now, without any evidence at all, Buttercup is your number one suspect. Now don't confuse this with likelihood. Prior tells you how likely a baby is to be the culprit before seeing the shapes, while likelihood tells you how likely you are to see a particular shape if that baby is the culprit. For example, Bubbles having an 80% likelihood of drawing an "s" does not mean she has an 80% probability of being guilty.

## <span class="sec-num">3.</span> Probabilistic Inference

Now you finally look down at your poor page , and you see that every single shape on the page is a curvy little "s". Uh oh, Bubbles.

<figure class="notebook">
<svg viewBox="-40 -25 880 460" role="img" aria-label="A notebook page covered in five red s-shaped scribbles">
  <rect x="15" y="15" width="800" height="400" rx="8" fill="#000" opacity=".07"/>
  <rect x="0" y="0" width="800" height="400" rx="8" fill="#fff" stroke="#c4c4c4"/>
  <g stroke="#dde8f3" stroke-width="2">
    <line x1="10" y1="50" x2="790" y2="50"/><line x1="10" y1="100" x2="790" y2="100"/>
    <line x1="10" y1="150" x2="790" y2="150"/><line x1="10" y1="200" x2="790" y2="200"/>
    <line x1="10" y1="250" x2="790" y2="250"/><line x1="10" y1="300" x2="790" y2="300"/>
    <line x1="10" y1="350" x2="790" y2="350"/>
  </g>
  <line x1="80" y1="10" x2="80" y2="390" stroke="#eeb9c9" stroke-width="2"/>
  <g fill="none" stroke="#a6a6a6" stroke-width="5" stroke-linecap="round">
    <path d="M-15,350 A23,9 0 0 1 31,350"/><path d="M-15,290 A23,9 0 0 1 31,290"/>
    <path d="M-15,230 A23,9 0 0 1 31,230"/><path d="M-15,170 A23,9 0 0 1 31,170"/>
    <path d="M-15,110 A23,9 0 0 1 31,110"/><path d="M-15,50 A23,9 0 0 1 31,50"/>
  </g>
  <g fill="none" stroke="#b30000" stroke-width="10" stroke-linecap="round" stroke-linejoin="round">
    <path transform="translate(180,120) rotate(-12)" d="M35,-35 C-50,-65 -55,5 0,0 C65,5 40,70 -40,40"/>
    <path transform="translate(370,130) rotate(15)"  d="M35,-35 C-50,-65 -55,5 0,0 C65,5 40,70 -40,40"/>
    <path transform="translate(610,110) rotate(-8)"  d="M35,-35 C-50,-65 -55,5 0,0 C65,5 40,70 -40,40"/>
    <path transform="translate(290,290) rotate(8)"   d="M35,-35 C-50,-65 -55,5 0,0 C65,5 40,70 -40,40"/>
    <path transform="translate(550,280) rotate(-15)" d="M35,-35 C-50,-65 -55,5 0,0 C65,5 40,70 -40,40"/>
  </g>
</svg>
</figure>

Now what you actually want is the opposite of the handwriting table. **You don't want to know what shape a baby draws, you want to know given this shape who is the one that drew it (Inference as we discussed before)**, and this flipping is exactly what Bayes' theorem does for you:

<div class="box-eq box-eq--bayes">
<div class="bayes">
  <span class="c-posterior">\(p(\text{culprit} \mid \text{shape})\)</span>
  <span>\(=\)</span>
  <span class="frac">
    <span class="frac-num"><span class="c-likelihood">\(p(\text{shape} \mid \text{culprit})\)</span> <span class="c-prior">\(p(\text{culprit})\)</span></span>
    <span class="frac-den c-evidence">\(p(\text{shape})\)</span>
  </span>
</div>
<p class="bayes-legend"><span class="c-posterior">Posterior</span><span class="c-likelihood">Likelihood</span><span class="c-prior">Prior</span><span class="c-evidence">Evidence</span></p>
</div>

<aside class="box-note">
<p class="box-note-title">Side note</p>
<ul>
  <li><span class="c-posterior">\(p(\text{culprit} \mid \text{shape})\)</span> is the probability of the culprit given we see a shape.</li>
  <li><span class="c-likelihood">\(p(\text{shape} \mid \text{culprit})\)</span> is the probability of a shape given a culprit will draw it.</li>
</ul>
<p>These two are different and they do not have to be the same. Generally one of the terms is the one to be found, and the other we already have information about from the past, like in this case \(p(\text{shape} \mid \text{culprit})\).</p>
</aside>

That bottom part $$p(\text{shape})$$ is the total probability of observing that shape, no matter who drew it. You get it by just adding up the top parts of every suspect:

<div class="box-eq">
<div class="eq-grid eq-grid--sum">
  <span>\(p(\text{shape}) =\)</span>
  <span class="c-buttercup">\(p(\text{shape} \mid \text{Buttercup})\) \(p(\text{Buttercup})\)</span>
  <span>\(+\)</span>
  <span class="c-bubbles">\(p(\text{shape} \mid \text{Bubbles})\) \(p(\text{Bubbles})\)</span>
</div>
</div>

The final probability we get is called the **<span class="c-posterior">Posterior Probability</span>**, our updated belief after seeing the evidence. So let us calculate the top part for one single shape, which in our case is an "s":

<div class="eq-grid eq-grid--calc">
  <span class="c-buttercup">\(\text{Buttercup:}\)</span>
  <span><span>\(p(\text{shape} \mid \text{Buttercup})\) \(p(\text{Buttercup})\)</span> <span class="eq-nowrap">\(= 0.2 \times 0.7 =\) <span class="c-buttercup">\(0.14\)</span></span></span>
  <span class="c-bubbles">\(\text{Bubbles:}\)</span>
  <span><span>\(p(\text{shape} \mid \text{Bubbles})\) \(p(\text{Bubbles})\)</span> <span class="eq-nowrap">\(= 0.8 \times 0.3 =\) <span class="c-bubbles">\(0.24\)</span></span></span>
</div>

Now that bottom part $$p(\text{shape})$$ is just the sum of these two:

<div class="eq-line">
  \(p(\text{shape}) =\) <span class="c-buttercup">\(0.14\)</span> \(+\) <span class="c-bubbles">\(0.24\)</span> \(= \boxed{0.38}\)
</div>

So you divide each top part by this total ($$0.38$$), and you get proper probabilities that add up to 1:

<div class="box-result">
<div class="eq-grid eq-grid--result">
  <span class="c-buttercup">\(p(\text{Buttercup} \mid \text{shape})\)</span>
  <span>\(= \dfrac{0.14}{0.38} \approx\)</span>
  <span class="c-buttercup">\(\boxed{37\%}\)</span>
  <span class="c-bubbles">\(p(\text{Bubbles} \mid \text{shape})\)</span>
  <span>\(= \dfrac{0.24}{0.38} \approx\)</span>
  <span class="c-bubbles">\(\boxed{63\%}\)</span>
</div>
</div>

<div class="pbar" role="img" aria-label="After one shape: Buttercup 37%, Bubbles 63%">
  <div class="pbar-track">
    <span class="seg bg-buttercup" style="width:36.84%">37%</span><span class="seg bg-bubbles" style="width:63.16%">63%</span>
  </div>
  <div class="pbar-legend"><span class="c-buttercup">Buttercup</span><span class="c-bubbles">Bubbles</span></div>
</div>

Interesting right. The "s" is pointing towards Bubbles, but still she is not caught yet, because Buttercup is still sitting at 37%. One small shape is simply not enough to cancel a whole life of good behaviour. This fight, between what the evidence is saying and what you already believed in your head, is the whole heart of inference.

But wait, it was never just one shape, the whole page is full of "s" shapes, let us say five of them. Remember we assumed only one baby drew all of them, and if we also assume each shape was drawn independently given that baby, then you just multiply all their likelihoods together. So the baby whose shape matches gets rewarded 5 times, and the baby whose shape does not match gets punished 5 times:

<div class="s-tiles" aria-hidden="true"><span>s</span><span>s</span><span>s</span><span>s</span><span>s</span></div>

<div class="eq-grid eq-grid--calc">
  <span class="c-buttercup">\(\text{Buttercup:}\)</span>
  <span>\((0.2)^5 \times 0.7 =\) <span class="c-buttercup">\(0.000224\)</span></span>
  <span class="c-bubbles">\(\text{Bubbles:}\)</span>
  <span>\((0.8)^5 \times 0.3 =\) <span class="c-bubbles">\(0.098304\)</span></span>
</div>

Now normalise again, and the verdict is very brutal:

<div class="box-result">
<div class="eq-grid eq-grid--result">
  <span class="c-buttercup">\(p(\text{Buttercup} \mid \text{all five shapes})\)</span>
  <span>\(\approx\)</span>
  <span class="c-buttercup">\(0.23\%\)</span>
  <span class="c-bubbles">\(p(\text{Bubbles} \mid \text{all five shapes})\)</span>
  <span>\(\approx\)</span>
  <span class="c-bubbles">\(99.77\%\)</span>
</div>
<div class="verdict">
  <div><strong class="c-buttercup">0.23%</strong><span class="c-buttercup">Buttercup</span></div>
  <div><strong class="c-bubbles">99.77%</strong><span class="c-bubbles">Bubbles</span></div>
</div>
</div>

So the sweet innocent never-did-anything-wrong Bubbles is almost certainly the one who did it. Her good reputation saved her for only one shape, but a full page of her favourite "s" totally buried her. Case closed (well, 99.77% closed).

<div class="evolution" role="img" aria-label="Buttercup versus Bubbles: 70/30 before the evidence, 37/63 after one shape, 0.23/99.77 after five shapes">
  <div class="pbar-legend pbar-legend--top"><span class="c-buttercup">Buttercup</span><span class="c-bubbles">Bubbles</span></div>
  <p class="evo-label">Before seeing the evidence</p>
  <div class="pbar-track">
    <span class="seg bg-buttercup" style="width:70%">70%</span><span class="seg bg-bubbles" style="width:30%">30%</span>
  </div>
  <p class="evo-label">After seeing one shape</p>
  <div class="pbar-track">
    <span class="seg bg-buttercup" style="width:36.84%">37%</span><span class="seg bg-bubbles" style="width:63.16%">63%</span>
  </div>
  <p class="evo-label">After seeing five shapes</p>
  <div class="pbar-track">
    <span class="seg bg-buttercup" style="width:0.23%;min-width:3px"></span><span class="seg bg-bubbles" style="width:99.77%">99.77%</span>
  </div>
  <p class="evo-note c-buttercup">0.23%</p>
</div>

And this is the whole probabilistic inference in one short story. You take what you already believed from before (the prior), then you see how well each suspect is explaining what you are actually seeing (the likelihood), you multiply them together, normalise, and get your updated belief (the posterior). And if you give it enough evidence, it can happily catch even the least expected suspect in the room, or save the one who was looking most guilty. Picking the suspect with the highest posterior probability is called **Maximum a Posteriori (MAP) Estimation**, which in our case happens to be poor Bubbles.

<div class="flow" aria-label="Prior times Likelihood, normalised, gives Posterior">
  <span class="flow-box flow-prior">Prior</span>
  <span class="flow-op">×</span>
  <span class="flow-box flow-likelihood">Likelihood</span>
  <span class="flow-arrow"><small>normalise</small>→</span>
  <span class="flow-box flow-posterior">Posterior</span>
</div>

<aside class="box-aside">
<p>(And if one day you grow up and start building quantum computers, you will meet this same idea again. The shapes will become the error syndromes and we will have to infer which logical Error (kid) caused it.)</p>
</aside>

<div class="tri-dots tri-dots--end" aria-hidden="true"><span class="bg-blossom"></span><span class="bg-buttercup"></span><span class="bg-bubbles"></span></div>

<p class="pdf-link">Prefer paper? <a href="{{ '/assets/prob_inference/probabilistic-inference-through-babies.pdf' | relative_url }}">Download this post as a PDF</a>.</p>
