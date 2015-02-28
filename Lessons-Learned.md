Lessons learned:

1.	Battery consumption of WS2812B LEDs is relatively high (we measured up to 150mA)
1.	Battery consumption of Wifi is also relatively high (Spark with Wifi consumes 150mA, without <50mA)
1.	Measuring capacity just with copper foil and resistors is tricky. E.g. when the spark is connected to a computer the capacity values change a lot more when touched than when it’s not connected. Also the noise is much higher when USB is connected.
1.	3D printing takes time and iterations.
1.	Wifi on the spark core can be tricky, especially when you try to push out http requests in very short time intervals. It works the best if the addressed server allows http keepAlive, but even then the spark (or probably the Wifi chip CC3000) every now and then blocked the whole core for 2-8 seconds.
