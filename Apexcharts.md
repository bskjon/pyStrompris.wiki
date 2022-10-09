# Today - simple
![image](https://user-images.githubusercontent.com/1101579/194777501-c7b5e1fb-8b44-413d-96fe-1aa104d007d8.png)

```yaml
type: custom:apexcharts-card
span:
  start: day
header:
  show: true
  title: Strømpris NO1
  show_states: true
  colorize_states: true
now:
  show: true
  label: Nå
series:
  - entity: sensor.electricity_price_no1_ost_norge
    show:
      in_header: raw
      legend_value: false
    extend_to: false
    float_precision: 3
    data_generator: |
      return entity.attributes.price_today.map((value, index) => {
        return [new Date(entity.attributes.price_start).setHours(index), value];
      });

```

# Today - Filled
![image](https://user-images.githubusercontent.com/1101579/194781165-0c0023d9-c7dc-4048-ae3a-be3550edd829.png)
```yaml
type: custom:apexcharts-card
span:
  start: day
header:
  show: true
  title: Strømpris NO1
  show_states: true
  colorize_states: true
now:
  show: true
  label: Nå
experimental:
  color_threshold: true
series:
  - entity: sensor.electricity_price_no1_ost_norge
    show:
      in_header: raw
      legend_value: false
    type: area
    curve: smooth
    stroke_width: 0
    float_precision: 3
    color: cyan
    color_threshold:
      - value: 0
        color: '#327d0d'
      - value: 1
        color: '#00ff00'
      - value: 2
        color: '#7d730d'
      - value: 5
        color: '#ff0000'
      - value: 10
        color: '#370000'
      - value: 20
        color: '#000000'
    data_generator: |
      return entity.attributes.price_today.map((value, index) => {
        return [new Date(entity.attributes.price_start).setHours(index), value];
      });
apex_config:
  grid:
    show: true
    borderColor: '#404040'

```

# Today + Day ahead
![image](https://user-images.githubusercontent.com/1101579/194781205-1081fb73-613c-4e35-ab2e-35f437438c88.png)
```yaml
type: custom:apexcharts-card
span:
  start: day
graph_span: 2d
header:
  show: true
  title: Strømpris NO1
  show_states: true
  colorize_states: true
now:
  show: true
  label: Nå
experimental:
  color_threshold: true
series:
  - entity: sensor.electricity_price_no1_ost_norge
    show:
      in_header: raw
      legend_value: false
    extend_to: false
    type: area
    curve: smooth
    stroke_width: 0
    float_precision: 3
    color: cyan
    color_threshold:
      - value: 0
        color: '#327d0d'
      - value: 1
        color: '#00ff00'
      - value: 2
        color: '#7d730d'
      - value: 5
        color: '#ff0000'
      - value: 10
        color: '#370000'
      - value: 20
        color: '#000000'
    data_generator: |
      var list1 = entity.attributes.price_today
      var list2 = entity.attributes.price_tomorrow
      var merged = list1.concat(list2)
      return merged.map((value, index) => {
        return [new Date(entity.attributes.price_start).setHours(index), value];
      });
apex_config:
  grid:
    show: true
    borderColor: '#404040'

```