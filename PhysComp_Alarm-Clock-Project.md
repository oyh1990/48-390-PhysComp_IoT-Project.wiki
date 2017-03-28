## Purpose
This is a project done for the Physical Computing Studio in Carnegie Mellon University. We were given a Raspberry Pi to work with to design an Internet of Things (IoT) project. 

## Parts
A Raspberry Pi was distributed to each of us and other parts depended on what the project needs.

* small size breadboard
* solenoid
* TIP 120
* bell
* button
* speaker
* power source for the solenoid
* GPIO cable
* jumper wires

## Project Idea
The main goal of the project was to design a super alarm that is run by an application or a website that gets activated once the user snoozes his/her normal alarm a certain time. 

Once the super alarm gets activated, the user needs to press the button for it to stop and solve a simple math problem that gets asked through the speaker. The user needs to submit the correct answer in order to stop the super alarm. If the answer is wrong or irrelevant the super alarm gets reactivated and the user needs to go through the process again until he/she gets it right. 

## Process
I first worked on laying out the pin-out for the solenoid and the button first to have it work through Raspberry Pi. I used festival for the math problem to be asked vocally through a speaker. Once the physical part was figured out, I had to have a server and a client that communicates with one another. 

The server was run on the Raspberry Pi and the client was run on a computer. Once the snooze count reaches a certain threshold, the super alarm gets activated and the server and the client gets connected. 

## Code
* The code has three components: 'server.py,' 'client.py,' and 'run.py.'

* The 'server.py' is what is run on the Raspberry Pi that gets communicated with the 'client.py' that gets run on a computer. 

* The 'run.py' is what allows the physical part of this project to work and is called by the 'server.py.'

### server
    import socket
    import subprocess as sp
    import time
    import random
    
     
    HOST = '128.237.253.177'   # Server IP or Hostname
    PORT = 12345    # Pick an open Port (1000+ recommended), must match the client sport
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    print 'Socket created'
    extProc = sp.Popen(['python','run.py']) 
    status = sp.Popen.poll(extProc) # status should be 'None'
    #managing error exception
    try:
        s.bind((HOST, PORT))
    except socket.error:
        print 'Bind failed '
         
    s.listen(5)
    print 'Socket awaiting messages'
    (conn, addr) = s.accept()
    print 'Connected'
    
    conn.send('type in "OFF"')
    
    # awaiting for message
    while True:
        data = conn.recv(1024)
        # process your message
        if data == 'OFF':               
        	num1 = random.randint(1, 10)
        	num2 = random.randint(1, 10)
        	answer = str(num1 * num2)
        	text = "What is " + str(num1) + " times " + str(num2)
        	sp.call('echo ' + text + ' |festival --tts', shell=True)
                conn.send(text)
        	answer1 = conn.recv(1024)
        	if(answer1==answer):
                reply = 'good morning!'
                sp.call('echo ' + reply + ' |festival --tts', shell=True)
                break
            else:
                reply='WRONG ANSWER! type "OFF" to get another question'
                conn.send(reply)
        else:
            reply = 'please type "OFF"'
            conn.send(reply)
    
    sp.Popen.terminate(extProc) # closes the process
    status = sp.Popen.poll(extProc) # st
    conn.close() # Close connections

### client
    import socket
    
    
    HOST = '128.237.253.177'   # Enter IP or Hostname of your server
    PORT = 12345    # Pick an open Port (1000+ recommended), must match the server port
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((HOST,PORT))
    
    print s.recv(1024)
    
    #Lets loop awaiting for your input
    while True:
    	command = raw_input('')
    	s.send(command)
    	reply = s.recv(1024)
    	print reply

### run

    import RPi.GPIO as GPIO
    import time
    import signal
    import sys
    
    pinS = 16
    pinB = 23
    count = 0
    sleeptime = 1
    
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(pinS, GPIO.OUT)
    GPIO.setup(pinB, GPIO.IN, pull_up_down=GPIO.PUD_UP)
    
    def signal_handler(signal, frame):
    	GPIO.cleanup()
    	sys.exit(0)
    signal.signal(signal.SIGINT, signal_handler)
    
    while True:
    	input_state = GPIO.input(pinB)
    	GPIO.output(pinS, False)
    	if (input_state == False) & (count < 3):
    		count+=1
    		time.sleep(sleeptime)
    		print('snooze: ' + str(count))
    
    	if count > 2:
    		GPIO.output(pinS, True)
    		time.sleep(0.05)
    		GPIO.output(pinS,False)
    		time.sleep(0.05)
    		input_state = False