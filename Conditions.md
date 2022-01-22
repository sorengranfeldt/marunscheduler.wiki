
> Available from version 1.4.0.0 and on

(to be described)

### Sample condition element
The following condition - when added to an item - will constrict that item to only run in the timespan of 7am to 5pm and only when the minutes of the hour is between 00 and 05 or between 30 and 35.

```xml
<Conditions Operator="And">
  <Condition xsi:type="Between" From="07:00" To="17:00" />
  <Condition xsi:type="SubCondition" Operator="And">
    <Condition xsi:type="WithinMinutesSpan" From="00" To="05" />
    <Condition xsi:type="WithinMinutesSpan" From="30" To="35" />
  </Condition>
</Conditions>
```