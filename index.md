---
---

# Latest Results


* **Humans should be revived:** {{ site.data.player_data.humanity_should_be_revived }}
* **Humans should remain extinct:** {{ site.data.player_data.humanity_should_remain_extinct }}
* **Beat Jacky at his game:** {{ site.data.player_data.his_game }}
* **Humans shot in total:** {{ site.data.player_data.amount_of_humans_shot }}

## Reasons for yes

{% for item in site.data.player_data.revived_because %}
* {{ item.revived_because }}
{% endfor %}

## Reasons for no
{% for item in site.data.player_data.remain_extinct_because %}
* {{ item.remain_extinct_because }}
{% endfor %}