## Requirements from a Video Streaming server:

- [ ] Create API & docs for devices to send video data stream to the server.
- [x] Ingestion specifications are to be followed but rtmp to begin with
- [x] Server side must be capable of storing the video data
- [x] H264 should be supported
- [ ] The architecture & code should be autoscalable at optimal cost
- [x] Egress specifications to include HLS as of now to be able to show on the web dashboard. Other output formats are to be finalised.
- [ ] Traffic of clients - 25 for POC
- [ ] How many clients can view at the same time each stream ? (total streams = #clients x #streams) 10 for POC.
- [ ] Single Camera Full screen Resolution, { Lower: 960 x 480 }, {base : 1280 x 720}, {higher: 1920 x 1080} 
- [ ] Dual Camera Full screen Resolution would be divided into two
- [ ] FPS - {lower: 15fps, base: 20fps, higher: 24fps}
- [ ] delay should not be more than 1-2s
- [x] variable bandwidth to be enabled based on the network speed
- [ ] Video recording should be the default mode. All the videos should be actively uploaded to the dashboard.
