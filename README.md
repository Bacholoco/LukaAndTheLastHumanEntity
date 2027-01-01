# LukaAndTheLastHumanEntity

A page that may display some information that is gathered from the game Luka and the Last Human Entity that I created.



\---

\---



\# Latest Results



\* should be: {{ site.data.player\_data.should\_be }}







\## Reasons



for yes

{% for item in site.data.player\_data\["because"] %}

\* {{ item.because }}

{% endfor %}



