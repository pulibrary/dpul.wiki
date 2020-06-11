For more background see [the relevant architecture decision record](https://github.com/pulibrary/pomegranate/blob/master/architecture-decisions/0003-synchronization-via-rabbitmq.md)

Capistrano's worker restart runs tasks for both sidekiq and sneakers workers.

Every message sent to the figgy_events fanout exchange is copied to every queue attached to that exchange. Figgy configures the exchange and other applications configure the queues.
  * General configuration is in pomegranate in `config/initializers/sneakers.rb`. The exchange here has to match the one configured in figgy.
  * The queue to use is in `app/workers/figgy_event_handler.rb`.
  * In Figgy, see `app/services/messaging_client` it uses a gem called `bunny`.
  * These are durable exchanges and durable queues. this means that even if there's no client connected they stick around.

If you need to look at a message from the queue, you can pull it out and set it to nack requeue, that way it will go back on the queue after you have retrieved it
  * In figgy use the cap task `cap production rabbitmq:console` to launch rabbitmq (vpn required; find password in ansible vault)
  * Go to queues > select queue > click "get message" (ack mode should be "Nack
message requeue true")

When you get it the payload is base64 encoded. You can cut / paste it into irb and do `Base64.decode64(payload)` to see the details of the message. The properties is also base64 encoded.