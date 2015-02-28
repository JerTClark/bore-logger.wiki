When to use track by $index
==========================

According to the [Angular doc](https://docs.angularjs.org/error/ngRepeat/dupes?p0=value%20in%20modal.values&p1=string:%27%20%22&p2=%27%20%22), this error happens when there are duplicate keys in an ngRepeat expression.

In cases when this happens (or might happen, such as in this app), the doc says to use **track by $index**,

>"...which will cause the items to be keyed by their position in the array instead of their value."

I'm glad to finally come across this situation and appreciate the **track by** syntax!