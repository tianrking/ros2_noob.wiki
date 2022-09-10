ros2 topic pub /subscriber_diy std_msgs/Int32 "data: 28" -t 1

ros2 topic echo xxx

sudo docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:humble serial --dev /dev/ttyACM0 -b 115200

```bash
1662815825.767103] info     | Root.cpp           | set_verbose_level        | logger setup           | verbose_level: 4
[1662815826.287222] info     | Root.cpp           | create_client            | create                 | client_key: 0x7CDA0302, session_id: 0x81
[1662815826.287330] info     | SessionManager.hpp | establish_session        | session established    | client_key: 0x7CDA0302, address: 0
[1662815826.335625] info     | ProxyClient.cpp    | create_participant       | participant created    | client_key: 0x7CDA0302, participant_id: 0x000(1)
[1662815826.340206] info     | ProxyClient.cpp    | create_topic             | topic created          | client_key: 0x7CDA0302, topic_id: 0x000(2), participant_id: 0x000(1)
[1662815826.342668] info     | ProxyClient.cpp    | create_publisher         | publisher created      | client_key: 0x7CDA0302, publisher_id: 0x000(3), participant_id: 0x000(1)
[1662815826.345629] info     | ProxyClient.cpp    | create_datawriter        | datawriter created     | client_key: 0x7CDA0302, datawriter_id: 0x000(5), publisher_id: 0x000(3)
[1662815826.349394] info     | ProxyClient.cpp    | create_topic             | topic created          | client_key: 0x7CDA0302, topic_id: 0x001(2), participant_id: 0x000(1)
[1662815826.353930] info     | ProxyClient.cpp    | create_publisher         | publisher created      | client_key: 0x7CDA0302, publisher_id: 0x001(3), participant_id: 0x000(1)
[1662815826.356838] info     | ProxyClient.cpp    | create_datawriter        | datawriter created     | client_key: 0x7CDA0302, datawriter_id: 0x001(5), publisher_id: 0x001(3)
[1662815826.361678] info     | ProxyClient.cpp    | create_topic             | topic created          | client_key: 0x7CDA0302, topic_id: 0x002(2), participant_id: 0x000(1)
[1662815826.364943] info     | ProxyClient.cpp    | create_subscriber        | subscriber created     | client_key: 0x7CDA0302, subscriber_id: 0x000(4), participant_id: 0x000(1)
[1662815826.368520] info     | ProxyClient.cpp    | create_datareader        | datareader created     | client_key: 0x7CDA0302, datareader_id: 0x000(6), subscriber_id: 0x000(4)
[1662815826.372275] info     | ProxyClient.cpp    | create_topic             | topic created          | client_key: 0x7CDA0302, topic_id: 0x003(2), participant_id: 0x000(1)
[1662815826.374362] info     | ProxyClient.cpp    | create_subscriber        | subscriber created     | client_key: 0x7CDA0302, subscriber_id: 0x001(4), participant_id: 0x000(1)
[1662815826.378724] info     | ProxyClient.cpp    | create_datareader        | datareader created     | client_key: 0x7CDA0302, datareader_id: 0x001(6), subscriber_id: 0x001(4)

```

/parameter_events
/pico_publisher_base
/pico_publisher_diy
/rosout
/subscriber_base
/subscriber_diy
