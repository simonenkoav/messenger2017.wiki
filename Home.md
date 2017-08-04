# Объявления классов модуля _Routing_
## Node 
**public:**

    Node (int port);

    void start(string ip, int port);

    void stop();

**private:**

    void onMessageReceive(byte* message, size_t size); 

    void sendMessage(Message msg, NodeInfo target); //посылает сообщение msg узлу target. msg уже заполнено там, где вызывается этот метод

## KBucketsManager

подумать о том, как пинговать — например, кинуть сюда callback из Node

**public:**

    KBucketsManager(NodeInfo nodeInfo); //принимает ноду, которой принадлежит

    void insert(NodeInfo nodeInfo); //вызывается каждый раз, когда приходит новое сообщение, метод содержит всю логику

    std::list<NodeInfo >getNodeInfo(UUID uuid); //возвращает K ближайших к этому uuid. Если в KBucket'е меньше чем K, то добавляет еще из своих. Если вообще в приципе меньше чем K, то возвращает всех
    
    
**private:**

    std::map<distance, KBucket> distanceToKBucket;

    

## KBucket 

**public:**

    bool insert(NodeInfo nodeInfo); //если получилось вставить — true, если нет — false и тогда KBucketManager пингует
   
    void forceIncert(NodeInfo newNodeInfo, NodeInfo deadNodeInfo); //если пинг не прошел, и надо насильно удалить последний и вставить новый в начало. deadNodeInfo — тот, который надо заменить. Надо проверить, что это он последний, потому что мог измениться список

    NodeInfo getLast(); //для пинга

    std::list<NodeInfo> getBucket() const;

**private:**

    std::list<NodeInfo> bucket;  

## NetworkConnector

**public:**

    NetworkConnector(int port, std::function onMessageReseiveCallback);

    void sendMessage(bytesArray, std::string ip, int port);

    void startAccept(); //начинает слушать
 
**private:**

    std::function onMessageReseiveCallback;

    socket;

    buffer; //в который читаем 

## Message

Возможно, базовый класс, от него наследуются Messages для каждого типа сообщения. Потому что разные сообщения хранят разные данные.

**public:**

    NodeInfo fromNode;
    
    enum class MessageType {FindNodeRequest, FindNodeResponse, ...}; //это перечисление будет использоваться также в мапе <тип_сообщения, функция_обработчик>

Артем, придумай, что с этим делать, коль уж ты ратовал за сериализацию. Надо договориться о протоколе. 


## CommandHandler

**public:**

    void handleMessage(Message message);


    


    

