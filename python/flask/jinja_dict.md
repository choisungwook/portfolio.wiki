# 개요
* jinja2에서 딕셔너리 출력

# 코드
* 파이썬 딕셔너리에서 접근할 떄 items()로 접근방식과 동일

```html
{% for user in users %}
    {% for key, value in user.items() %}
        <p>{{key}}: {{value}}</p>
    {% endfor %}
{% endfor %}
```
