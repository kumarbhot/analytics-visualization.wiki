## Organizing the data into an orderly manner

![Field order and relationships]( https://github.com/KumarBhot/analytics-visualization/blob/master/design-research/bot-data-fields/data-order.png?raw=true )

Here is the logical order of the fields
1. Week
2. Day
3. BotChannel
4. Subcategory
5. Category
6. NumMessages, AvgResponseTime, Sentiment
7. NumUniqUsers

These data fields can then be organized into three layers (as shown in the figure above):
  * The first layer is that of `Week`, `Day`, `BotChannel`, `Subcategory` and `Category`
  * The `NumMessages`, `AvgResponseTime` and `Sentiment` makes the second layer
  * `NumUniqUsers` is always derived at a Day level and in context of BotChannel, Subcategory and the Category