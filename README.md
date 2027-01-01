\---

\---



\# Latest Results



\* should be: {{ site.data.player\_data.should\_be }}







\## Reasons



for yes

{% for item in site.data.player\_data\["because"] %}

\* {{ item.because }}

{% endfor %}



