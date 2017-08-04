# Объявления классов
## Node 
**public:**

Node (int port);

void start(string bootstrap);
void stop();

**private:**

void onMessageReceive(byte* message, size_t size); 

void sendMessage(Message msg, NodeInfo target); //посылает сообщение msg узлу target. msg уже заполнено там, где вызывается этот метод


