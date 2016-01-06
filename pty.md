Logic.cpp:  rx().publishStateEvent.connect(mem_fun(*this, &Logic::publishStateEvent));
Voter.h: class Voter : public Rx

So: Voter::publishStateEvent -> Logic::publishStateEvent -> state_pty

How to bind Logic::state_py to modules like Voter?
pty->dataReceived.connect()
Maybe just make it 'easy' and use zeroMQ? But we have no threads, only pty is running as 'async'.
So Logic needs to handle the dataReceived and call methods based on prefix which are then connected to by the modules? Could the modules register themselves with that dataReceived method?
Logic sets up rx's, which set up the voter? Is this correct?
  Logic.cpp: m_rx = RxFactory::createNamedRx - has property voter_factory