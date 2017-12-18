Prom.go is the file that contains all the prometheus metrics and such.

it has:

```golang
PromSpeaker = prometheus.NewGauge(
```
```golang
PromInSession = prometheus.NewGauge(
```
```golang
InboundTCP = prometheus.NewGauge(
```
```golang
OutboundTCP = prometheus.NewGauge(
```
```golang
PromDiscussionParticipants = prometheus.NewGauge(
```
```golang
ENDOutboundTCP = prometheus.NewGauge(
```
```golang
ABORTOutboundTCP = prometheus.NewGauge(
```
```golang
INVOutboundTCP = prometheus.NewGauge(
```
```golang
JoinsOrLeaves = prometheus.NewGauge(
```
```golang
QueueSize = prometheus.NewGauge(
```

It has a function to initialize these metrics so it can be scraped.

```golang
func init(){
	prometheus.MustRegister(INVOutboundTCP)
	prometheus.MustRegister(ABORTOutboundTCP)
	prometheus.MustRegister(ENDOutboundTCP)
	prometheus.MustRegister(PromDiscussionParticipants)
	prometheus.MustRegister(OutboundTCP)
	prometheus.MustRegister(InboundTCP)
	prometheus.MustRegister(PromSpeaker)
	prometheus.MustRegister(PromInSession)
	prometheus.MustRegister(JoinsOrLeaves)
	prometheus.MustRegister(QueueSize)

}
```

And a serve metrics function that the API will use to serve the metrics in the correct format.

```golang
func ServceMetrics (w http.ResponseWriter, r *http.Request)
```