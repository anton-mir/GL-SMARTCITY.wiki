### How to change json message
To change json message you have to change code in following files in following places.

``````
./sbc-platform/src/sbc-car/src/logger/main.c - call of "generate_json" function
./sbc-platform/src/sbc-car/src/logger/networking.c - call of "generate_json" function(not active)
./sbc-platform/src/sbc-car/src/logger/sender.c - definition of "generate_json" function
./sbc-platform/src/sbc-car/src/logger/sender.h - declaration of "generate_json" function
./sbc-platform/src/IC-Lib/libcluster/cluster.cpp - definition of "state_parse" function and cluster_state struct
``````
Json message has to include:
 - "state" argument
 - "type" argument