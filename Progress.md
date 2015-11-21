##21.11.2015
- MOV: module revised, new functions implemented etc.
- BAL: started to implement response handling for received messages (only transmitting msg, if not waiting for response for current motor)

##06.09.2015
- RBF_ucReadOnlyFromTail implemented (used to check incomming messages)
- first (short) test successful
- todo: implement more mov functions in bal layer for incomming status packet messages
- error detected: buffer over zero -> last or first byte overwritten

##23.08.2015
- New project (DrivePlatform3) created because old had wrong relative paths
- new module "MOVE" added
- todo: bpl must wait for response before transmitting next servo message
- todo: add buffers for "none servo messages"

##21.08.2015
- BPL_CDS5500_GetMessage implement to detect incomming servo messages (status packet)

##28.07.2015
- disabling rx-isr in HAL_TransmitByte() eliminated (error)
- TODO: implement idle detection, adapt bal layer (motor messages)
- rx and tx tested successful! seems to work pretty well now :dancers:

## 23.07.2015
- BPL module revised (now using ring buffer module)
- BPL module test activated (to be tested!)

## 16.06.2015
- Ring Buffer Module revised, zero byte implemented for head = tail.
- Test almost complete, Todo: revise RBF_ucTailByteOut (last length byte not deleted)

## 28.05.2015
- Ring Buffer Module Test, error in concept for incrementing / decrementing head or tail (solution ideas: http://en.wikipedia.org/wiki/Circular_buffer)
- Todo: Revise whole concept

## 20.05.2015
- Ring Buffer Module (RBF): design added, basic functions and test for registering buffers implemented

## 14.05.2015
- error in BPL module found -> ring buffer overflow in function BPL_TransmitMessage
- todo: revise design for BPL

## 14.05.2015
- Design added ([wiki/Design](https://github.com/martinschalk/roboticscode/wiki/Design))
- servo message structure revised (length error found)

## 23.02.2015
- error found! ring buffer overrunning in function BPL_TransmitMessage() 

## 21.02.2015
- error module created and RxCount, TxCount registered to be observed by error handler 
- compiler warning eliminated (cast) 
- ticket for cm3 reset problem opened at cypress forum: http://www.cypress.com/?app=forum&id=2233&rID=108020 
- problem temporarily solved by creating new project (DrivePlatform2)

## 12.02.2015
- task scheduler implemented 
- bal test added (ping) 
- error expected in TMR module, probably exceeding number of timers, seems to be a pointer problem 

## 20.01.2015
- USB to UART Bridge driver installed 
- RealTerm installed and tested 
- Psoc Design adjusted (Test Uart deactivated, rx-pin configured as input) 
- function !HAL_GetByte tested by sending messages with RealTerm --> receiving something different, bit oder inverted? 

## 13.01.2015
- structure of motor message revised and adjusted in bal and bpl module (not yet tested)

## 20.10.2014
- Transmit chain tested and revised - fixed linker problem (!BAL_SendMsg = !BAL_SendServoMsg)

## 11.10.2014
- Servo messages !Ping() and CheckResponse() prepared 
- Error codes of Response Packet implemented

## 15.08.2014
- Problem with new PSoC Creator 3.0 solved
- Software timer module created and tested 
- Bus implemented (hal, bpl, bal) 
- Bus tests with second uart 

## 27.07.2014
- Project started 
- SVN server and wiki page prepared 
- prototype of bus created 