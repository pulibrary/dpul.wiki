These notes are incomplete but may be expanded in the future.

Capistrano's worker restart runs tasks for both sidekiq and sneakers workers.

Every message sent to the figgy_events fanout exchange is copied to every queue attached to that exchange. Figgy configures the exchange and other applications configure the queues.
  * Config is in pomegranate; config/initializers/sneakers. The exchange here has to match the one configured in figgy. The queue to use is inside the `figgy_event_handler`.
  * In Figgy, see `app/services/messaging_client` it uses a gem called `bunny`.
  * These are durable exchanges and durable queues. this means that even if there's no client connected they stick around.

If you need to look at a message from the queue, you can pull it out and set it to nack requeue, that way it will go back on the queue after you have retrieved it. When you get it the payload is base64 encoded. Do `Base64.decode64(payload)` to see the details of the message. The properties is also base64 encoded.