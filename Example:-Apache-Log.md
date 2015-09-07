# Apache Log

Taking the 2 days Apache logs from [Logstash 10-minute Tutorial](http://www.logstash.net/docs/1.4.2/tutorials/10-minute-walkthrough/) as sample dataset.

# Applying Parallel Sets

![apache parsets](https://raw.githubusercontent.com/coxchen/searchbot/master/doc/searchbot-apache-parsets.png)

```edn
{
 :type "parsets" :id "parsets"
 :height 600 :width 1000
 :agg {:terms [:request :verb :response]}
 :dimensions {:show true :size 10}
}
```
