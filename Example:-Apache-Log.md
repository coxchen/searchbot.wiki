# Applying Parallel Sets

```edn
{
 :header-text "searchbot"
 :menu {:top-open? false :sub-open? false :selected {} :cm nil}

 :es-count 0
 :agg {:div {:width "90%" :height 300}
       :show-summary false}

 :poll-interval 60000
 :es-settings {:default {:filter {:match_all {}}}
               :url-count "/es/apache/_count"
               :url-agg "/es/apache/_search"}

 :aggregators []

 :widgets [
           [
            {:type "parsets" :id "parsets"
             :height 600 :width 1000
             :agg {:terms [:request :verb :response]}
             :dimensions {:show true :size 10}}
            ]
           ]
 }
```
