---
layout: post
title: I put an entire English–⁠Italian pocket translator in the space of an SMS
date: 2027-01-01
permalink: /one-sms-translator/
summary: One 160-character text message teaches a phone 250 Italian nouns, 108 other words and how to build sentences with them.
invite: Watch the film and see how it works
color: "#ffc21f"
hero: /media/sms-harbour.jpg
hero_alt: A phone showing one text message full of odd symbols, in front of a colourful Italian harbour
share_image: /media/sms-translator-poster.jpg
published: true
---

One text message, 160 characters long. Before it arrives, the app on the phone knows no Italian. After it arrives, the phone can turn thousands of English sentences into Italian, with no internet connection.

<figure class="wide">
<video controls playsinline preload="none" poster="/media/sms-translator-poster.jpg" src="/media/sms-translator.mp4"></video>
<figcaption>The whole story in 90 seconds. Captions only, no sound.</figcaption>
</figure>

## This is the translator

<figure class="sms">
<p role="img" aria-label="The 160-character message, a dense mix of letters, accents and symbols"><span>&#117;</span><span>&#113;</span><span>&#58;</span><span>&#931;</span><span>&#118;</span><span>&#165;</span><span>&#209;</span><span>&#63;</span><span>&#926;</span><span>&#45;</span><span>&#61;</span><span>&#233;</span><span>&#74;</span><span>&#61;</span><span>&#101;</span><span>&#72;</span><span>&#249;</span><span>&#67;</span><span>&#928;</span><span>&#230;</span><span>&#76;</span><span>&#33;</span><span>&#198;</span><span>&#163;</span><span>&#120;</span><span>&#81;</span><span>&#87;</span><span>&#106;</span><span>&#106;</span><span>&#54;</span><span>&#216;</span><span>&#214;</span><span>&#43;</span><span>&#37;</span><span>&#201;</span><span>&#214;</span><span>&#67;</span><span>&#56;</span><span>&#103;</span><span>&#115;</span><span>&#111;</span><span>&#197;</span><span>&#52;</span><span>&#77;</span><span>&#934;</span><span>&#42;</span><span>&#45;</span><span>&#242;</span><span>&#45;</span><span>&#104;</span><span>&#248;</span><span>&#84;</span><span>&#119;</span><span>&#163;</span><span>&#33;</span><span>&#90;</span><span>&#113;</span><span>&#112;</span><span>&#934;</span><span>&#109;</span><span>&#209;</span><span>&#77;</span><span>&#40;</span><span>&#232;</span><span>&#48;</span><span>&#112;</span><span>&#34;</span><span>&#65;</span><span>&#100;</span><span>&#216;</span><span>&#77;</span><span>&#70;</span><span>&#196;</span><span>&#47;</span><span>&#106;</span><span>&#98;</span><span>&#199;</span><span>&#248;</span><span>&#191;</span><span>&#216;</span><span>&#114;</span><span>&#54;</span><span>&#118;</span><span>&#38;</span><span>&#62;</span><span>&#201;</span><span>&#116;</span><span>&#161;</span><span>&#81;</span><span>&#116;</span><span>&#201;</span><span>&#209;</span><span>&#72;</span><span>&#196;</span><span>&#98;</span><span>&#167;</span><span>&#44;</span><span>&#58;</span><span>&#923;</span><span>&#100;</span><span>&#112;</span><span>&#87;</span><span>&#220;</span><span>&#923;</span><span>&#58;</span><span>&#86;</span><span>&#48;</span><span>&#113;</span><span>&#95;</span><span>&#101;</span><span>&#55;</span><span>&#165;</span><span>&#65;</span><span>&#88;</span><span>&#934;</span><span>&#56;</span><span>&#121;</span><span>&#197;</span><span>&#102;</span><span>&#196;</span><span>&#230;</span><span>&#74;</span><span>&#936;</span><span>&#114;</span><span>&#209;</span><span>&#114;</span><span>&#70;</span><span>&#76;</span><span>&#242;</span><span>&#63;</span><span>&#57;</span><span>&#48;</span><span>&#199;</span><span>&#62;</span><span>&#40;</span><span>&#95;</span><span>&#249;</span><span>&#79;</span><span>&#63;</span><span>&#50;</span><span>&#236;</span><span>&#165;</span><span>&#242;</span><span>&#41;</span><span>&#199;</span><span>&#937;</span><span>&#57;</span><span>&#57;</span><span>&#68;</span><span>&#220;</span><span>&#104;</span><span>&#197;</span><span>&#59;</span><span>&#236;</span><span>&#229;</span><span>&#42;</span><span>&#69;</span><span>&#78;</span><span>&#201;</span><span>&#47;</span></p>
<figcaption>The actual message. It looks like noise because no space is wasted.</figcaption>
</figure>

It isn't one translated sentence in disguise. It holds 250 nouns, 108 other words, and the endings and grammar switches needed to put them together. Everything Italian that the phone ever says comes from these 160 characters.

<fieldset class="try">
<legend>Pick a sentence to see its answer</legend>
<label><input type="radio" name="s" checked>Where is the beach?<span lang="it">Dov’è la spiaggia?</span></label>
<label><input type="radio" name="s">When does the museum open?<span lang="it">Quando apre il museo?</span></label>
<label><input type="radio" name="s">Can I leave my bag here?<span lang="it">Posso lasciare la mia borsa qui?</span></label>
<label><input type="radio" name="s">Where can I buy a ticket?<span lang="it">Dove posso comprare un biglietto?</span></label>
<label><input type="radio" name="s">I need a doctor.<span lang="it">Ho bisogno di un dottore.</span></label>
<label><input type="radio" name="s">The room is cold.<span lang="it">La camera è fredda.</span></label>
<label><input type="radio" name="s">The train leaves at seven.<span lang="it">Il treno parte alle sette.</span></label>
<label><input type="radio" name="s">A table for two at eight, please.<span lang="it">Un tavolo per due alle otto, per favore.</span></label>
</fieldset>

These are real answers from the translator, recorded here so you can look through them. There are more than 2,400 ready-made sentences like these, and the translator also lets you type your own.

## How do you fit a language in a text?

You don't, if you write it out. The Italian words alone would fill about 15 messages. A standard GSM-7 text holds 160 characters — 140 packed bytes, or **1,108 usable yes-or-no answers** once you leave room for clean alphabet encoding. So the entire design is about spending every bit only where Italian surprises you.

<figure class="wide">
<img src="/media/sms-pipeline.svg" alt="System split showing the 3.1 MB zero-Italian phone app combined with the 1,108-bit 160-character SMS to produce an offline English-Italian translator" loading="lazy" decoding="async">
<figcaption>What lives on the phone before the text arrives (3.1 MB, zero Italian) versus what travels inside the single 160-character SMS (1,108 bits).</figcaption>
</figure>

**Guess from the family.** The preinstalled app (about 3.1 MB) contains zero Italian, but it does know 23 related Romance languages — such as Spanish, French, Portuguese, Latin and regional relatives — plus a spelling model trained only on stand-in languages. If night is *noche*, *nuit* and *noite*, then *notte* is an easy guess. The message only has to say "yes, carry on", spending roughly one bit. A word like *spiaggia* looks nothing like *playa*, *plage* or *praia*, so arithmetic coding has to spell it out bit by bit.

<figure class="cost">
<div class="easy"><b>notte<small>night</small></b><i aria-hidden="true"><u></u></i></div>
<div><b>spiaggia<small>beach</small></b><i aria-hidden="true"><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u><u></u></i></div>
<figcaption>Space used in the message, in yes-or-no answers: about 1 for notte, about 24 for spiaggia. I kept the beach anyway. What is Italy without it?</figcaption>
</figure>

**Agree on the list first.** Sender and phone share the same numbered list of English words. The message never spends a single bit on English; it only fills in the Italian side in agreed order.

**Teach patterns and switches, not phrases.** Rather than hardcoding Italian grammar in the app, the phone holds a menu of grammatical switches — word order, articles, verb endings, politeness and negation patterns — each with working alternatives. A handful of bits in the SMS flips those switches to Italian, so one pattern like "Can I leave my ___ here?" immediately works across all 250 nouns.

It also works backwards. Once the phone decodes the Italian vocabulary and endings from the text, it can parse replies from locals — so when someone answers *Il museo chiude alle sei*, the phone tells you that the museum closes at six.

## What it can't do

This is a pocket translator, not a replacement for the big ones.

- My latest test used 200 new, freely worded requests. It answered 84 of them. When it can't help, it says so and suggests the closest thing it can say.
- Some answers are simpler than the question. It always shows what it actually said in English, so you can check.
- Long replies from locals come out word by word, and some of those words are guesses. I wouldn't trust a guess about medicine, allergies or money.
- The app itself is not in the message. It takes about 3.1 megabytes, and it includes English grammar, the related languages and the switch alternatives. All the Italian is in the message, though close relatives like Corsican and Sicilian naturally share many spellings with Italian.
- For now it runs as a self-contained browser page that works offline. It has not been tested over a live mobile carrier or built as a phone app that intercepts incoming texts automatically.

## Why do it?

Because 160 characters is a wonderful limit. We are used to translators that need a huge model or a connection. I wanted to know how little you really have to send when the other side is ready to listen. The answer is less than I expected: one text.
