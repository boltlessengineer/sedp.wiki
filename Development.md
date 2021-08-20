1. Install go 1.15 or later.
2. Install ngrok.
3. Move to `/broker/goMQTTBroker` folder and run `./main --host localhost -p 1883`
4. Move to `/server` folder and run `go run ./server.go`
5. Run `./ngrok http 8000`
6. Open `<ngrok host url>/static/` to view the frontend.