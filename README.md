---
---

# Latest Results

* **His game:** {{ site.data.player_data.his_game }}
* **Should be:** {{ site.data.player_data.should_be }}

## Reasons for yes

{% for item in site.data.player_data.because %}
* {{ item.because }}
{% endfor %}
