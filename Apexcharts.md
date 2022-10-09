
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