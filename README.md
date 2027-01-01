# LukaAndTheLastHumanEntity

A page that may display some information that is gathered from the game Luka and the Last Human Entity that I created.



\---

\---



\# Latest Results



* Humanity should be revived: {{ site.data.player\_data.humanity\_should\_be\_revived }}
* Humanity should remain extinct: {{ site.data.player\_data.humanity\_should\_remain\_extinct }}
* 



\## Reasons



for yes

{% for item in site.data.player\_data\["revived\_because"] %}

\* {{ item.revived\_because }}

{% endfor %}



for no

{% for item in site.data.player\_data\["because\_no"] %}

\* {{ item.because }}

{% endfor %}



