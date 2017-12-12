There are several different ways to measure the processing latency.

# Measure latency with jack_iodelay
Here is one example:
1. Configure your sound card correctly, e.g., adjust the volume with <code>alsamixer</code>
2. Start byobu: <code>byobu</code> (Instead, you can also use different terminals with Ctrl+Alt+F2, Ctrl+Alt+F3, ... or connect several times via ssh)
   1. With byobu, split the window in three tiles, e.g, pressing Shift+F2 twice.
   2. Toggle between the windows with Shift+F3 and Shift+F4
3. Start Jack in one terminal: <code>jackd -dalsa -dhw:audioinjectorpi -p48 -n2 -r48000 -s</code>
4. Start jack_iodelay in another terminal: <code>jack_iodelay</code>
5. Start njconnect in the last terminal and press "a"
6. Connect "jack_delay:out" with "system:playback_1" and "system:capture_1" with "jack_delay:in"
7. Read out the delay: In my example **3.587 ms**