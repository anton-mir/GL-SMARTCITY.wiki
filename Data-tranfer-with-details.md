**Data transfer**

1) /dev/ttyUSB0 115200 -> xlgyrod -> XLGYRO_PACKET_STRUCT -> 127.0.0.1:11333 -> sbc car obdlogger -> json for IC-Lib

2) NMEA file -> FakeGPS -> tty port (uart) -> GPSD listen port -> APIv2(nowadays gpsd is in new v3 api, maybe update?) -> sbc-car obdlogger -> json for IC-Lib

3) can AT -> parser in obdlogger -> json for IC-Lib

4) json for IC-Lib -> first connect with cluster (init 40880 port) then send (40701 port) -> must be processing to v2x, logic, HMI, but now it repack to json again -> cloudhub -> json for cloud -> mqtt -> encode -> cloud

**Input to xlgyrod from GLStarterKit**

![](https://photos.google.com/share/AF1QipPUc2QdgVIjYENVGFVbdAwdziDIfiJCVLdUo5otZketNUGYASKnSfL8BTFA89t8Jw/photo/AF1QipOKaYai5z36ZDDUfoiE9rl7dIa6Mhzwgld536rI?key=bzY2VENIc2x1LXk1Q2drOEZvT2J2YUlPS3U4V0tB)

**Filling output data from xlgyrod**
src/sbc-car/src/logger/xlgyro_data_processor.h

```
#define XLGYRO_TRAILER_SIZE                 (4)
#define XLGYRO_TRAILER_VALUE                (0xA5)
#define XLGYRO_PREAMBULE_VALUE              (0xAA55)

typedef enum
{
    E_X_AXIS = 0,
    E_Y_AXIS,
    E_Z_AXIS,
    E_AXIS_COUNT
} AXISES;

typedef struct AXIS_DOUBLE_VALUE_STRUCT
{
    double axisValue[E_AXIS_COUNT];
} AXIS_DOUBLE_VALUE_S;

typedef struct XLGYRO_DATA_STRUCT
{
    AXIS_DOUBLE_VALUE_S current;
    AXIS_DOUBLE_VALUE_S min;
    AXIS_DOUBLE_VALUE_S max;
    AXIS_DOUBLE_VALUE_S averaged;
} XLGYRO_DATA_S;

typedef struct XLGYRO_PACKET_STRUCT
{
    uint16_t preambule1;
    uint16_t preambule2;
    XLGYRO_DATA_S data;
    bool isObstacle;
    uint8_t trailer[XLGYRO_TRAILER_SIZE];
} XLGYRO_PACKET_S;
```
Sending function:
```
static void xlGyroSendData(XLGYRO_DATA_S *pData, bool isObstacle)
    {
    uint8_t idx = 0;
    XLGYRO_PACKET_S packet = { 0 };

    packet.preambule1 = XLGYRO_PREAMBULE_VALUE;
    packet.preambule2 = XLGYRO_PREAMBULE_VALUE;
    memcpy(&packet.data, pData, sizeof(XLGYRO_DATA_S));
    packet.isObstacle = isObstacle;

    for (idx = 0; idx < XLGYRO_TRAILER_SIZE; ++idx)
    {
        packet.trailer[idx] = XLGYRO_TRAILER_VALUE;
    }

    XlGyroServerSendToClients((uint8_t*)&packet, sizeof(XLGYRO_PACKET_S));
    }
```

**Json format input to IC-Cluster parsing**

src/IC-Lib/libcluster/cluster.cpp

**Json format output sending to cloud**

src/sbc-car/src/logger/sender.c