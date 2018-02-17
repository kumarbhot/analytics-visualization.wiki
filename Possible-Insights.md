## Organizing the data into an orderly manner

### Here is the logical order of the fields
1. Week
2. Day
3. BotChannel
4. Subcategory
5. Category
6. NumMessages, AvgResponseTime, Sentiment
7. NumUniqUsers

### These data fields can then be organized into three layers:

![Field order and relationships]( https://github.com/KumarBhot/analytics-visualization/blob/master/design-research/bot-data-fields/data-order.png?raw=true )

  * The first layer is that of `Week`, `Day`, `BotChannel`, `Subcategory` and `Category`
  * The `NumMessages`, `AvgResponseTime` and `Sentiment` makes the second layer
  * `NumUniqUsers` is always derived at a Day level and in context of BotChannel, Subcategory and the Category

## Meaningful Workflows

### How to calculate the total number of possible Insights among these data fields?

A straight mathematical answer with 9 fields is 362,880 [`P ( n , r ) = n ! ( n − r ) !`]. But majority of those combinations would be useless and moreover, meaningless.

After being able to order and organize the data fields through the above mentioned arrangement, zeroing on the meaningful possibilities becomes easy. Here are the steps:

1. Keep the `NumUniqUsers` aside - that's going to be only a single insight
2. Start with the top field, one at a time and go in the downward direction to count meaningful combinations
3. While on a field and calculating combinations, do not consider the fields above the cursor
4. The base axis is only Layer-1 fields

Taking this approach helped deriving the following **33 possibilities** for the Insights

***

**Week** as the base
```
1. Aggregate Intent vs Aggregate Help Interactions
2. Aggregate Messages
3. Aggregate Messages per Channel
4. Aggregate Messages per Subcategory
5. Aggregate Messages per Subcategory per Channel
6. Aggregate Messages per Category
7. Aggregate Messages per Category per Channel
8. Aggregate AvgResponseTime per Category
9. Aggregate AvgResponseTime per Category per Channel
10. Aggregate Sentiment per Category
11. Aggregate Sentiment and aggregate AvgResponseTime per Category
```
**Day** as the base
```
12. Aggregate Intent vs Aggregate Help Interactions
13. Aggregate Messages
14. Aggregate Messages per Channel
15. Aggregate Messages per Subcategory
16. Aggregate Messages per Subcategory per Channel
17. Aggregate Messages per Category
18. Aggregate Messages per Category per Channel
19. Aggregate AvgResponseTime per Category
20. Aggregate AvgResponseTime per Category per Channel
21. Aggregate Sentiment per Category
22. Aggregate Sentiment and aggregate AvgResponseTime per Category
23. Aggregate NumUniqUsers per Category per Channel
```
**BotChannel** as the base
```
24. (All Aggregates) NumMessages, AvgResponseTime, Sentiment
```
**Subcategory** as the base
```
25. Aggregate NumMessages
26. Aggregate NumMessages per Category
27. Aggregate AvgResponseTime
28. Aggregate AvgResponseTime per Category
29. Aggregate Sentiment
30. Aggregate Sentiment per Category
```
**Category** as the base
```
31. Aggregate NumMessages
32. Aggregate AvgResponseTime
33. Aggregate Sentiment
```