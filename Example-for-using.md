Welcome to the simpleMODBUSRTU wiki!

`first create object for 2 class , give address to slave (as 1 in this example)`

`//-------------------- create instance---------------------//`
``modbusRTU rtu (1);                            // contruct modbus RTU Class default address = 1``
``userData userdata;                            // contruct userdata input class``

`//---- update value in the register by this method--------//`
  `rtu.writeReg( 100 , 0);        `
  `rtu.writeReg( 250 , 1);`

`//------------------------- push input buffer from uart and buffer size to object userdata -----------------//`
`//  then push userdata to object modbus. If the request is function 4 and request available register. It will response to //  serial port automatically.`
`//  by the way the can be changed to return a output buffer rather than to send it directly to the port.`

`userdata.inputData(inputBuffer,bufferIndex);`
        `if(userdata.crcCheck())                                          // modbus protocol received , check CRC`
        `{`
          `rtu.responseMsg(userdata.get_Data(),userdata.get_dataCount()); // modbus Function`
        `}`