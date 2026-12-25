# Command tables

A script made this list from the `.komand` files: 1173 entries.
Do not edit by hand.


## `66101A/66101A.komand` — 66101A


### set (152)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Calibrate_Status` | `CAL:STAT <value>` | bool | yes |
| `Set_Calibrate_Status_OFF` | `CAL:STAT OFF` |  | yes |
| `Set_Calibrate_Status_ON` | `CAL:STAT ON` |  | yes |
| `Set_Current` | `CURR <value>` | numeric |  |
| `Set_Current_Trigger` | `CURR:TRIG <value>` | numeric | yes |
| `Set_Display_Window_Status` | `DISP:WIND:STAT <value>` | bool | yes |
| `Set_Display_Window_Status_OFF` | `DISP:WIND:STAT OFF` |  | yes |
| `Set_Display_Window_Status_ON` | `DISP:WIND:STAT ON` |  | yes |
| `Set_Initiate_Continuous` | `INIT:CONT <value>` | bool | yes |
| `Set_Initiate_Continuous_OFF` | `INIT:CONT OFF` |  | yes |
| `Set_Initiate_Continuous_ON` | `INIT:CONT ON` |  | yes |
| `Set_Output` | `OUTP <state>` | bool |  |
| `Set_Output_OFF` | `OUTP OFF` |  | yes |
| `Set_Output_ON` | `OUTP ON` |  | yes |
| `Set_Output_Dfi_Link` | `OUTP:DFI:LINK "<value>"` | enum | yes |
| `Set_Output_Dfi_Link_CC` | `OUTP:DFI:LINK "CC"` |  | yes |
| `Set_Output_Dfi_Link_CV` | `OUTP:DFI:LINK "CV"` |  | yes |
| `Set_Output_Dfi_Link_ESB` | `OUTP:DFI:LINK "ESB"` |  | yes |
| `Set_Output_Dfi_Link_MAV` | `OUTP:DFI:LINK "MAV"` |  | yes |
| `Set_Output_Dfi_Link_OFF` | `OUTP:DFI:LINK "OFF"` |  | yes |
| `Set_Output_Dfi_Link_OPC` | `OUTP:DFI:LINK "OPC"` |  | yes |
| `Set_Output_Dfi_Link_OPER` | `OUTP:DFI:LINK "OPER"` |  | yes |
| `Set_Output_Dfi_Link_QUES` | `OUTP:DFI:LINK "QUES"` |  | yes |
| `Set_Output_Dfi_Link_RQS` | `OUTP:DFI:LINK "RQS"` |  | yes |
| `Set_Output_Dfi_Link_SUM3` | `OUTP:DFI:LINK "SUM3"` |  | yes |
| `Set_Output_Dfi_Source` | `OUTP:DFI:SOUR <value>` | enum | yes |
| `Set_Output_Dfi_Source_LINK` | `OUTP:DFI:SOUR LINK` |  | yes |
| `Set_Output_Dfi_Status` | `OUTP:DFI:STAT <value>` | bool | yes |
| `Set_Output_Dfi_Status_OFF` | `OUTP:DFI:STAT OFF` |  | yes |
| `Set_Output_Dfi_Status_ON` | `OUTP:DFI:STAT ON` |  | yes |
| `Set_Output_Protection_Delay` | `OUTP:PROT:DEL <value>` | numeric | yes |
| `Set_Output_Relay` | `OUTP:REL <value>` | bool | yes |
| `Set_Output_Relay_OFF` | `OUTP:REL OFF` |  | yes |
| `Set_Output_Relay_ON` | `OUTP:REL ON` |  | yes |
| `Set_Output_Relay_Polarity` | `OUTP:REL:POL <value>` | enum | yes |
| `Set_Output_Relay_Polarity_NORM` | `OUTP:REL:POL NORM` |  | yes |
| `Set_Output_Relay_Polarity_REV` | `OUTP:REL:POL REV` |  | yes |
| `Set_Output_Relay_Status` | `OUTP:REL:STAT <value>` | bool | yes |
| `Set_Output_Relay_Status_OFF` | `OUTP:REL:STAT OFF` |  | yes |
| `Set_Output_Relay_Status_ON` | `OUTP:REL:STAT ON` |  | yes |
| `Set_Output_Status` | `OUTP:STAT <value>` | bool | yes |
| `Set_Output_Status_OFF` | `OUTP:STAT OFF` |  | yes |
| `Set_Output_Status_ON` | `OUTP:STAT ON` |  | yes |
| `Set_Output_Ttltrg_Link` | `OUTP:TTLT:LINK "<value>"` | enum | yes |
| `Set_Output_Ttltrg_Link_CC` | `OUTP:TTLT:LINK "CC"` |  | yes |
| `Set_Output_Ttltrg_Link_CV` | `OUTP:TTLT:LINK "CV"` |  | yes |
| `Set_Output_Ttltrg_Link_ESB` | `OUTP:TTLT:LINK "ESB"` |  | yes |
| `Set_Output_Ttltrg_Link_LSC` | `OUTP:TTLT:LINK "LSC"` |  | yes |
| `Set_Output_Ttltrg_Link_MAV` | `OUTP:TTLT:LINK "MAV"` |  | yes |
| `Set_Output_Ttltrg_Link_OFF` | `OUTP:TTLT:LINK "OFF"` |  | yes |
| `Set_Output_Ttltrg_Link_OPC` | `OUTP:TTLT:LINK "OPC"` |  | yes |
| `Set_Output_Ttltrg_Link_OPER` | `OUTP:TTLT:LINK "OPER"` |  | yes |
| `Set_Output_Ttltrg_Link_QUES` | `OUTP:TTLT:LINK "QUES"` |  | yes |
| `Set_Output_Ttltrg_Link_RQS` | `OUTP:TTLT:LINK "RQS"` |  | yes |
| `Set_Output_Ttltrg_Link_RTG` | `OUTP:TTLT:LINK "RTG"` |  | yes |
| `Set_Output_Ttltrg_Link_STC` | `OUTP:TTLT:LINK "STC"` |  | yes |
| `Set_Output_Ttltrg_Link_STS` | `OUTP:TTLT:LINK "STS"` |  | yes |
| `Set_Output_Ttltrg_Link_SUM3` | `OUTP:TTLT:LINK "SUM3"` |  | yes |
| `Set_Output_Ttltrg_Link_TDC` | `OUTP:TTLT:LINK "TDC"` |  | yes |
| `Set_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR <value>` | enum | yes |
| `Set_Output_Ttltrg_Source_BUS` | `OUTP:TTLT:SOUR BUS` |  | yes |
| `Set_Output_Ttltrg_Source_EXT` | `OUTP:TTLT:SOUR EXT` |  | yes |
| `Set_Output_Ttltrg_Source_HOLD` | `OUTP:TTLT:SOUR HOLD` |  | yes |
| `Set_Output_Ttltrg_Source_LINK` | `OUTP:TTLT:SOUR LINK` |  | yes |
| `Set_Output_Ttltrg_Status` | `OUTP:TTLT:STAT <value>` | bool | yes |
| `Set_Output_Ttltrg_Status_OFF` | `OUTP:TTLT:STAT OFF` |  | yes |
| `Set_Output_Ttltrg_Status_ON` | `OUTP:TTLT:STAT ON` |  | yes |
| `Set_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL <value>` | numeric | yes |
| `Set_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_List_Step` | `SOUR:LIST:STEP <value>` | enum | yes |
| `Set_Source_List_Step_AUTO` | `SOUR:LIST:STEP AUTO` |  | yes |
| `Set_Source_List_Step_ONCE` | `SOUR:LIST:STEP ONCE` |  | yes |
| `Set_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV <value>` | numeric | yes |
| `Set_Source_Current_Mode` | `SOURce:CURRent:MODE <value>` | enum | yes |
| `Set_Source_Current_Mode_FIX` | `SOURce:CURRent:MODE FIX` |  | yes |
| `Set_Source_Current_Mode_LIST` | `SOURce:CURRent:MODE LIST` |  | yes |
| `Set_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe <value>` | bool | yes |
| `Set_Source_Current_Protection_Status_OFF` | `SOURce:CURRent:PROTection:STATe OFF` |  | yes |
| `Set_Source_Current_Protection_Status_ON` | `SOURce:CURRent:PROTection:STATe ON` |  | yes |
| `Set_Source_List_Count` | `SOURce:LIST:COUNt <value>` | integer | yes |
| `Set_Source_List_Dwel` | `SOURce:LIST:DWEL<chan> <value>` | integer | yes |
| `Set_Source_Voltage_Mode` | `SOURce:VOLTage:MODE <value>` | enum | yes |
| `Set_Source_Voltage_Mode_FIX` | `SOURce:VOLTage:MODE FIX` |  | yes |
| `Set_Source_Voltage_Mode_LIST` | `SOURce:VOLTage:MODE LIST` |  | yes |
| `Set_Status_Operation` | `STAT:OPER <value>` | enum | yes |
| `Set_Status_Operation_Enable` | `STAT:OPER:ENAB <value>` | integer | yes |
| `Set_Status_Operation_Event` | `STAT:OPER:EVEN <value>` | integer | yes |
| `Set_Status_Operation_Ntransition` | `STAT:OPER:NTR <value>` | integer | yes |
| `Set_Status_Operation_Ptransition` | `STAT:OPER:PTR <value>` | integer | yes |
| `Set_Status_Questionable` | `STAT:QUES <value>` | unknown | yes |
| `Set_Status_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Status_Questionable_Ntransition` | `STAT:QUES:NTR <value>` | integer | yes |
| `Set_Status_Questionable_Ptransition` | `STAT:QUES:PTR <value>` | integer | yes |
| `Set_Trigger_Delay` | `TRIG:DEL <value>` | numeric | yes |
| `Set_Trigger_Link` | `TRIG:LINK "<value>"` | enum | yes |
| `Set_Trigger_Link_CC` | `TRIG:LINK "CC"` |  | yes |
| `Set_Trigger_Link_CV` | `TRIG:LINK "CV"` |  | yes |
| `Set_Trigger_Link_ESB` | `TRIG:LINK "ESB"` |  | yes |
| `Set_Trigger_Link_LSC` | `TRIG:LINK "LSC"` |  | yes |
| `Set_Trigger_Link_MAV` | `TRIG:LINK "MAV"` |  | yes |
| `Set_Trigger_Link_OFF` | `TRIG:LINK "OFF"` |  | yes |
| `Set_Trigger_Link_OPC` | `TRIG:LINK "OPC"` |  | yes |
| `Set_Trigger_Link_OPER` | `TRIG:LINK "OPER"` |  | yes |
| `Set_Trigger_Link_QUES` | `TRIG:LINK "QUES"` |  | yes |
| `Set_Trigger_Link_RQS` | `TRIG:LINK "RQS"` |  | yes |
| `Set_Trigger_Link_RTG` | `TRIG:LINK "RTG"` |  | yes |
| `Set_Trigger_Link_STC` | `TRIG:LINK "STC"` |  | yes |
| `Set_Trigger_Link_STS` | `TRIG:LINK "STS"` |  | yes |
| `Set_Trigger_Link_SUM3` | `TRIG:LINK "SUM3"` |  | yes |
| `Set_Trigger_Link_TDC` | `TRIG:LINK "TDC"` |  | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_HOLD` | `TRIG:SOUR HOLD` |  | yes |
| `Set_Trigger_Source_LINK` | `TRIG:SOUR LINK` |  | yes |
| `Set_Trigger_Source_TTLT` | `TRIG:SOUR TTLT` |  | yes |
| `Set_Trigger_Start_Link` | `TRIG:STAR:LINK "<value>"` | enum | yes |
| `Set_Trigger_Start_Link_CC` | `TRIG:STAR:LINK "CC"` |  | yes |
| `Set_Trigger_Start_Link_CV` | `TRIG:STAR:LINK "CV"` |  | yes |
| `Set_Trigger_Start_Link_ESB` | `TRIG:STAR:LINK "ESB"` |  | yes |
| `Set_Trigger_Start_Link_LSC` | `TRIG:STAR:LINK "LSC"` |  | yes |
| `Set_Trigger_Start_Link_MAV` | `TRIG:STAR:LINK "MAV"` |  | yes |
| `Set_Trigger_Start_Link_OFF` | `TRIG:STAR:LINK "OFF"` |  | yes |
| `Set_Trigger_Start_Link_OPC` | `TRIG:STAR:LINK "OPC"` |  | yes |
| `Set_Trigger_Start_Link_OPER` | `TRIG:STAR:LINK "OPER"` |  | yes |
| `Set_Trigger_Start_Link_QUES` | `TRIG:STAR:LINK "QUES"` |  | yes |
| `Set_Trigger_Start_Link_RQS` | `TRIG:STAR:LINK "RQS"` |  | yes |
| `Set_Trigger_Start_Link_RTG` | `TRIG:STAR:LINK "RTG"` |  | yes |
| `Set_Trigger_Start_Link_STC` | `TRIG:STAR:LINK "STC"` |  | yes |
| `Set_Trigger_Start_Link_STS` | `TRIG:STAR:LINK "STS"` |  | yes |
| `Set_Trigger_Start_Link_SUM3` | `TRIG:STAR:LINK "SUM3"` |  | yes |
| `Set_Trigger_Start_Link_TDC` | `TRIG:STAR:LINK "TDC"` |  | yes |
| `Set_Trigger_Start_Delay` | `TRIGger:STARt:DELay <value>` | numeric | yes |
| `Set_Trigger_Start_Source` | `TRIGger:STARt:SOURce <value>` | enum | yes |
| `Set_Trigger_Start_Source_BUS` | `TRIGger:STARt:SOURce BUS` |  | yes |
| `Set_Trigger_Start_Source_EXT` | `TRIGger:STARt:SOURce EXT` |  | yes |
| `Set_Trigger_Start_Source_HOLD` | `TRIGger:STARt:SOURce HOLD` |  | yes |
| `Set_Trigger_Start_Source_LINK` | `TRIGger:STARt:SOURce LINK` |  | yes |
| `Set_Trigger_Start_Source_TTLT` | `TRIGger:STARt:SOURce TTLT` |  | yes |
| `Set_Voltage` | `VOLT <value>` | numeric |  |
| `Set_Voltage_Alc_Source` | `VOLT:ALC:SOUR <value>` | enum | yes |
| `Set_Voltage_Protection` | `VOLT:PROT <value>` | numeric | yes |
| `Set_Voltage_Sense_Source` | `VOLT:SENS:SOUR <value>` | enum | yes |
| `Set_Voltage_Trigger` | `VOLT:TRIG <value>` | numeric | yes |

### do (65)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Calibrate_Aut` | `CAL:AUT` |  | yes |
| `Do_Calibrate_Current` | `CAL:CURR` |  | yes |
| `Do_Calibrate_Current_Data` | `CAL:CURR:DATA` |  | yes |
| `Do_Calibrate_Current_Level` | `CAL:CURR:LEV` |  | yes |
| `Do_Calibrate_Passcode` | `CAL:PASS` |  | yes |
| `Do_Calibrate_Sav` | `CAL:SAV` |  | yes |
| `Do_Calibrate_Voltage` | `CAL:VOLT` |  | yes |
| `Do_Calibrate_Voltage_Data` | `CAL:VOLT:DATA` |  | yes |
| `Do_Calibrate_Voltage_Level` | `CAL:VOLT:LEV` |  | yes |
| `Do_Calibrate_Voltage_Protection` | `CAL:VOLT:PROT` |  | yes |
| `Do_Current_Immediate` | `CURR:IMM` |  | yes |
| `Do_Current_Level` | `CURR:LEV` |  | yes |
| `Do_Current_Level_Immediate` | `CURR:LEV:IMM` |  | yes |
| `Do_Current_Level_Trigger` | `CURR:LEV:TRIG` |  | yes |
| `Do_Current_List` | `CURR:LIST` |  | yes |
| `Do_Current_Mode` | `CURR:MODE` |  | yes |
| `Do_Current_Mode_List` | `CURR:MODE:LIST` |  | yes |
| `Do_Current_Protection_Status` | `CURR:PROT:STAT` |  | yes |
| `Do_Current_Protection` | `CURRent:PROTection` |  | yes |
| `Do_Display_Status` | `DISP:STAT` |  | yes |
| `Do_Immediate_Amplitude` | `:IMMediate:AMPLitude` |  | yes |
| `Do_Initiate_Immediate` | `INIT:IMM` |  | yes |
| `Select_Channel` | `INST:NSEL <chan>` |  | yes |
| `Do_List_Count` | `LIST:COUN` |  | yes |
| `Do_List_Current` | `LIST:CURR` |  | yes |
| `Do_List_Dwel` | `LIST:DWEL` |  | yes |
| `Do_List_Step` | `LIST:STEP` |  | yes |
| `Do_List_Voltage` | `LIST:VOLT` |  | yes |
| `Output_OFF` | `OUTP OFF` |  |  |
| `S1_OFF` | `OUTP OFF` |  | yes |
| `Output_ON` | `OUTP ON` |  |  |
| `S1_ON` | `OUTP ON` |  | yes |
| `Do_Output_Dfi` | `OUTP:DFI` |  | yes |
| `Do_Output_Protection` | `OUTP:PROT` |  | yes |
| `Do_Output_Protection_Clear` | `OUTP:PROT:CLE` |  | yes |
| `Do_Output_Ttltrg` | `OUTP:TTLT` |  | yes |
| `Do_Protection_Clear` | `OUTPut:PROTection:CLEar` |  | yes |
| `Do_Source_Voltage_Level_Immediate_Amplitude` | `SOUR:VOLT:LEV:IMM:AMPL` |  | yes |
| `Do_Source_Current_Level` | `SOURce:CURRent:LEVel` |  | yes |
| `Do_Source_Current_Level_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_Currlev_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_List` | `SOURce:LIST` |  | yes |
| `Do_Source_List_Current` | `SOURce:LIST:CURRent` |  | yes |
| `Do_Source_List_Voltage` | `SOURce:LIST:VOLTage` |  | yes |
| `Do_Source_Voltage_Level` | `SOURce:VOLTage:LEVel` |  | yes |
| `Do_Source_Voltage_Level_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltlev_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltage_Protection` | `SOURce:VOLTage:PROTection` |  | yes |
| `Do_Status_Pre` | `STAT:PRE` |  | yes |
| `Do_Trigger_Immediate` | `TRIG:IMM` |  | yes |
| `Do_Trigger_Start_Immediate` | `TRIGger:STARt:IMMediate` |  | yes |
| `Do_Ttltrg_Link` | `TTLT:LINK` |  | yes |
| `Do_Voltage_Immediate` | `VOLT:IMM` |  | yes |
| `Do_Voltage_Level` | `VOLT:LEV` |  | yes |
| `Do_Voltage_Level_Immediate` | `VOLT:LEV:IMM` |  | yes |
| `Do_Voltage_Level_Trigger` | `VOLT:LEV:TRIG` |  | yes |
| `Do_Voltage_List` | `VOLT:LIST` |  | yes |
| `Do_Voltage_Mode` | `VOLT:MODE` |  | yes |
| `Do_Voltage_Protection_Level` | `VOLT:PROT:LEV` |  | yes |
| `Do_Voltage_Tiug` | `VOLT:TIUG` |  | yes |

### rig (2)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_S1_Levels` | `VOLT <volt>;:CURR <curr>` | numeric | yes |
| `Set_Levels` | `VOLT <voltage>;:CURR <current>` | numeric |  |

### nab (72)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Opt` | `*OPT?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Calibrate_Status` | `CALibrate:STATe?` |  | yes |
| `Get_Current_Trigger` | `CURR:TRIG?` |  | yes |
| `Get_Display_Window_Status` | `DISPlay:WINDow:STAT?` |  | yes |
| `Get_Immediate_Amplitude` | `:IMMediate:AMPlitude?` |  | yes |
| `Get_Initiate_Continuous` | `INITiate:CONTinuous?` |  | yes |
| `Get_List_Current_Points` | `LIST:CURR:POIN?` |  | yes |
| `Get_List_Dwel_Points` | `LIST:DWEL:POIN?` |  | yes |
| `Get_List_Voltage_Points` | `LIST:VOLT:POIN?` |  | yes |
| `Get_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  |  |
| `Get_Output_Relay_Status` | `OUTP:REL:STAT?` |  | yes |
| `Get_Output_Relay` | `OUTP:REL?` |  | yes |
| `Get_Output_Ttltrg_Link` | `OUTP:TTLT:LINK?` |  | yes |
| `Get_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR?` |  | yes |
| `Get_Output_Ttltrg_Status` | `OUTP:TTLT:STAT?` |  | yes |
| `Get_Output_Dfi_Link` | `OUTPut:DFI:LINK?` |  | yes |
| `Get_Output_Dfi_Source` | `OUTPut:DFI:SOUR?` |  | yes |
| `Get_Output_Dfi_Status` | `OUTPut:DFI:STATe?` |  | yes |
| `Get_Output_Protection_Delay` | `OUTPut:PROTection:DELay?` |  | yes |
| `Get_Output_Relay_Polarity` | `OUTPut:RELay:POLarity?` |  | yes |
| `Get_Output_Status` | `OUTPut:STATe?` |  | yes |
| `Get_Questionable_Event` | `QUES:EVEN?` |  | yes |
| `Get_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL?` |  | yes |
| `Get_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_List_Dwel_Points` | `SOUR:LIST:DWEL:POIN?` |  | yes |
| `Get_Source_List_Dwel` | `SOUR:LIST:DWEL?` |  | yes |
| `Get_Source_List_Step` | `SOUR:LIST:STEP?` |  | yes |
| `Get_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV?` |  | yes |
| `Get_Source_Voltage_Sense` | `SOUR:VOLT:SENS?` |  | yes |
| `Get_Source_Current_Mode` | `SOURce:CURRent:MODE?` |  | yes |
| `Get_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe?` |  | yes |
| `Get_Source_List_Count` | `SOURce:LIST:COUNt?` |  | yes |
| `Get_Source_List_Current_Points` | `SOURce:LIST:CURRent:POINts?` |  | yes |
| `Get_Source_List_Dwfl_Points` | `SOURce:LIST:DWFL1:POINts?` |  | yes |
| `Get_Source_List_Voltage_Points` | `SOURce:LIST:VOLTage:POINts?` |  | yes |
| `Get_Source_Voltage_Mode` | `SOURce:VOLTage:MODE?` |  | yes |
| `Get_Source_Voltage_Sense_Source` | `SOURce:VOLTage:SENSe:SOURce?` |  | yes |
| `Get_Souri_Voltage_Level_Immediate_Amplitude` | `SOURI:VOLT:LEV:IMM:AMPL?` |  | yes |
| `Get_Status_Operation_Condition` | `STAT:OPER:COND?` |  | yes |
| `Get_Status_Operation_Enable` | `STAT:OPER:ENAB?` |  | yes |
| `Get_Status_Operation_Event` | `STAT:OPER:EVEN?` |  | yes |
| `Get_Status_Operation_Ntransition` | `STAT:OPER:NTR?` |  | yes |
| `Get_Status_Operation_Ptransition` | `STAT:OPER:PTR?` |  | yes |
| `Get_Status_Operation` | `STAT:OPER?` |  | yes |
| `Questionable_Condition` | `STAT:QUES:COND?` |  |  |
| `Get_Status_Questionable_Enable` | `STAT:QUES:ENAB?` |  | yes |
| `Get_Status_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_Status_Questionable` | `STAT:QUES?` |  | yes |
| `Get_Status_Questionable_Ntransition` | `STATus:QUEStionable:NTRansition?` |  | yes |
| `Get_Status_Questionable_Ptransition` | `STATus:QUEStionable:PTRansitiion?` |  | yes |
| `Read_Error` | `SYST:ERR?` |  |  |
| `Get_System_Version` | `SYST:VERS?` |  | yes |
| `Get_Trigger_Delay` | `TRIG:DEL?` |  | yes |
| `Get_Trigger_Link` | `TRIG:LINK?` |  | yes |
| `Get_Trigger_Source` | `TRIG:SOUR?` |  | yes |
| `Get_Trigger_Start_Delay` | `TRIGger:STARt:DELay?` |  | yes |
| `Get_Trigger_Start_Link` | `TRIGger:STARt:LINK?` |  | yes |
| `Get_Trigger_Start_Source` | `TRIGger:STARt:SOURce?` |  | yes |
| `Get_Voltage_Alc_Source` | `VOLT:ALC:SOUR?` |  | yes |
| `Get_Voltage_Protection` | `VOLT:PROT?` |  | yes |
| `Get_Voltage_Sense_Source` | `VOLT:SENS:SOUR?` |  | yes |
| `Get_Voltage_Trigger` | `VOLT:TRIG?` |  | yes |
| `module_settings` | `VOLT?;:CURR?;:OUTP?;:MEAS:VOLT?;:MEAS:CURR?;:STAT:OPER:COND?` |  |  |

## `66102A/66102A.komand` — 66102A


### set (151)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Calibrate_Status` | `CAL:STAT <value>` | bool | yes |
| `Set_Calibrate_Status_OFF` | `CAL:STAT OFF` |  | yes |
| `Set_Calibrate_Status_ON` | `CAL:STAT ON` |  | yes |
| `Set_Current` | `CURR <value>` | numeric |  |
| `Set_Current_Trigger` | `CURR:TRIG <value>` | numeric | yes |
| `Set_Display_Window_Status` | `DISP:WIND:STAT <value>` | bool | yes |
| `Set_Display_Window_Status_OFF` | `DISP:WIND:STAT OFF` |  | yes |
| `Set_Display_Window_Status_ON` | `DISP:WIND:STAT ON` |  | yes |
| `Set_Initiate_Continuous` | `INIT:CONT <value>` | bool | yes |
| `Set_Initiate_Continuous_OFF` | `INIT:CONT OFF` |  | yes |
| `Set_Initiate_Continuous_ON` | `INIT:CONT ON` |  | yes |
| `Set_Output` | `OUTP <state>` | bool |  |
| `Set_Output_OFF` | `OUTP OFF` |  | yes |
| `Set_Output_ON` | `OUTP ON` |  | yes |
| `Set_Output_Dfi_Link` | `OUTP:DFI:LINK "<value>"` | enum | yes |
| `Set_Output_Dfi_Link_CC` | `OUTP:DFI:LINK "CC"` |  | yes |
| `Set_Output_Dfi_Link_CV` | `OUTP:DFI:LINK "CV"` |  | yes |
| `Set_Output_Dfi_Link_ESB` | `OUTP:DFI:LINK "ESB"` |  | yes |
| `Set_Output_Dfi_Link_MAV` | `OUTP:DFI:LINK "MAV"` |  | yes |
| `Set_Output_Dfi_Link_OFF` | `OUTP:DFI:LINK "OFF"` |  | yes |
| `Set_Output_Dfi_Link_OPC` | `OUTP:DFI:LINK "OPC"` |  | yes |
| `Set_Output_Dfi_Link_OPER` | `OUTP:DFI:LINK "OPER"` |  | yes |
| `Set_Output_Dfi_Link_QUES` | `OUTP:DFI:LINK "QUES"` |  | yes |
| `Set_Output_Dfi_Link_RQS` | `OUTP:DFI:LINK "RQS"` |  | yes |
| `Set_Output_Dfi_Link_SUM3` | `OUTP:DFI:LINK "SUM3"` |  | yes |
| `Set_Output_Dfi_Source` | `OUTP:DFI:SOUR <value>` | enum | yes |
| `Set_Output_Dfi_Source_LINK` | `OUTP:DFI:SOUR LINK` |  | yes |
| `Set_Output_Dfi_Status` | `OUTP:DFI:STAT <value>` | bool | yes |
| `Set_Output_Dfi_Status_OFF` | `OUTP:DFI:STAT OFF` |  | yes |
| `Set_Output_Dfi_Status_ON` | `OUTP:DFI:STAT ON` |  | yes |
| `Set_Output_Protection_Delay` | `OUTP:PROT:DEL <value>` | numeric | yes |
| `Set_Output_Relay` | `OUTP:REL <value>` | bool | yes |
| `Set_Output_Relay_OFF` | `OUTP:REL OFF` |  | yes |
| `Set_Output_Relay_ON` | `OUTP:REL ON` |  | yes |
| `Set_Output_Relay_Polarity` | `OUTP:REL:POL <value>` | enum | yes |
| `Set_Output_Relay_Polarity_NORM` | `OUTP:REL:POL NORM` |  | yes |
| `Set_Output_Relay_Polarity_REV` | `OUTP:REL:POL REV` |  | yes |
| `Set_Output_Relay_Status` | `OUTP:REL:STAT <value>` | bool | yes |
| `Set_Output_Relay_Status_OFF` | `OUTP:REL:STAT OFF` |  | yes |
| `Set_Output_Relay_Status_ON` | `OUTP:REL:STAT ON` |  | yes |
| `Set_Output_Status` | `OUTP:STAT <value>` | bool | yes |
| `Set_Output_Status_OFF` | `OUTP:STAT OFF` |  | yes |
| `Set_Output_Status_ON` | `OUTP:STAT ON` |  | yes |
| `Set_Output_Ttltrg_Link` | `OUTP:TTLT:LINK "<value>"` | enum | yes |
| `Set_Output_Ttltrg_Link_CC` | `OUTP:TTLT:LINK "CC"` |  | yes |
| `Set_Output_Ttltrg_Link_CV` | `OUTP:TTLT:LINK "CV"` |  | yes |
| `Set_Output_Ttltrg_Link_ESB` | `OUTP:TTLT:LINK "ESB"` |  | yes |
| `Set_Output_Ttltrg_Link_LSC` | `OUTP:TTLT:LINK "LSC"` |  | yes |
| `Set_Output_Ttltrg_Link_MAV` | `OUTP:TTLT:LINK "MAV"` |  | yes |
| `Set_Output_Ttltrg_Link_OFF` | `OUTP:TTLT:LINK "OFF"` |  | yes |
| `Set_Output_Ttltrg_Link_OPC` | `OUTP:TTLT:LINK "OPC"` |  | yes |
| `Set_Output_Ttltrg_Link_OPER` | `OUTP:TTLT:LINK "OPER"` |  | yes |
| `Set_Output_Ttltrg_Link_QUES` | `OUTP:TTLT:LINK "QUES"` |  | yes |
| `Set_Output_Ttltrg_Link_RQS` | `OUTP:TTLT:LINK "RQS"` |  | yes |
| `Set_Output_Ttltrg_Link_RTG` | `OUTP:TTLT:LINK "RTG"` |  | yes |
| `Set_Output_Ttltrg_Link_STC` | `OUTP:TTLT:LINK "STC"` |  | yes |
| `Set_Output_Ttltrg_Link_STS` | `OUTP:TTLT:LINK "STS"` |  | yes |
| `Set_Output_Ttltrg_Link_SUM3` | `OUTP:TTLT:LINK "SUM3"` |  | yes |
| `Set_Output_Ttltrg_Link_TDC` | `OUTP:TTLT:LINK "TDC"` |  | yes |
| `Set_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR <value>` | enum | yes |
| `Set_Output_Ttltrg_Source_BUS` | `OUTP:TTLT:SOUR BUS` |  | yes |
| `Set_Output_Ttltrg_Source_EXT` | `OUTP:TTLT:SOUR EXT` |  | yes |
| `Set_Output_Ttltrg_Source_HOLD` | `OUTP:TTLT:SOUR HOLD` |  | yes |
| `Set_Output_Ttltrg_Source_LINK` | `OUTP:TTLT:SOUR LINK` |  | yes |
| `Set_Output_Ttltrg_Status` | `OUTP:TTLT:STAT <value>` | bool | yes |
| `Set_Output_Ttltrg_Status_OFF` | `OUTP:TTLT:STAT OFF` |  | yes |
| `Set_Output_Ttltrg_Status_ON` | `OUTP:TTLT:STAT ON` |  | yes |
| `Set_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL <value>` | numeric | yes |
| `Set_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_List_Step` | `SOUR:LIST:STEP <value>` | enum | yes |
| `Set_Source_List_Step_AUTO` | `SOUR:LIST:STEP AUTO` |  | yes |
| `Set_Source_List_Step_ONCE` | `SOUR:LIST:STEP ONCE` |  | yes |
| `Set_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV <value>` | numeric | yes |
| `Set_Source_Current_Mode` | `SOURce:CURRent:MODE <value>` | enum | yes |
| `Set_Source_Current_Mode_FIX` | `SOURce:CURRent:MODE FIX` |  | yes |
| `Set_Source_Current_Mode_LIST` | `SOURce:CURRent:MODE LIST` |  | yes |
| `Set_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe <value>` | bool | yes |
| `Set_Source_Current_Protection_Status_OFF` | `SOURce:CURRent:PROTection:STATe OFF` |  | yes |
| `Set_Source_Current_Protection_Status_ON` | `SOURce:CURRent:PROTection:STATe ON` |  | yes |
| `Set_Source_List_Count` | `SOURce:LIST:COUNt <value>` | integer | yes |
| `Set_Source_List_Dwel` | `SOURce:LIST:DWEL<chan> <value>` | integer | yes |
| `Set_Source_Voltage_Mode` | `SOURce:VOLTage:MODE <value>` | enum | yes |
| `Set_Source_Voltage_Mode_FIX` | `SOURce:VOLTage:MODE FIX` |  | yes |
| `Set_Source_Voltage_Mode_LIST` | `SOURce:VOLTage:MODE LIST` |  | yes |
| `Set_Status_Operation` | `STAT:OPER <value>` | enum | yes |
| `Set_Status_Operation_Enable` | `STAT:OPER:ENAB <value>` | integer | yes |
| `Set_Status_Operation_Event` | `STAT:OPER:EVEN <value>` | integer | yes |
| `Set_Status_Operation_Ntransition` | `STAT:OPER:NTR <value>` | integer | yes |
| `Set_Status_Operation_Ptransition` | `STAT:OPER:PTR <value>` | integer | yes |
| `Set_Status_Questionable` | `STAT:QUES <value>` | unknown | yes |
| `Set_Status_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Status_Questionable_Ntransition` | `STAT:QUES:NTR <value>` | integer | yes |
| `Set_Status_Questionable_Ptransition` | `STAT:QUES:PTR <value>` | integer | yes |
| `Set_Trigger_Delay` | `TRIG:DEL <value>` | numeric | yes |
| `Set_Trigger_Link` | `TRIG:LINK "<value>"` | enum | yes |
| `Set_Trigger_Link_CC` | `TRIG:LINK "CC"` |  | yes |
| `Set_Trigger_Link_CV` | `TRIG:LINK "CV"` |  | yes |
| `Set_Trigger_Link_ESB` | `TRIG:LINK "ESB"` |  | yes |
| `Set_Trigger_Link_LSC` | `TRIG:LINK "LSC"` |  | yes |
| `Set_Trigger_Link_MAV` | `TRIG:LINK "MAV"` |  | yes |
| `Set_Trigger_Link_OFF` | `TRIG:LINK "OFF"` |  | yes |
| `Set_Trigger_Link_OPC` | `TRIG:LINK "OPC"` |  | yes |
| `Set_Trigger_Link_OPER` | `TRIG:LINK "OPER"` |  | yes |
| `Set_Trigger_Link_QUES` | `TRIG:LINK "QUES"` |  | yes |
| `Set_Trigger_Link_RQS` | `TRIG:LINK "RQS"` |  | yes |
| `Set_Trigger_Link_RTG` | `TRIG:LINK "RTG"` |  | yes |
| `Set_Trigger_Link_STC` | `TRIG:LINK "STC"` |  | yes |
| `Set_Trigger_Link_STS` | `TRIG:LINK "STS"` |  | yes |
| `Set_Trigger_Link_SUM3` | `TRIG:LINK "SUM3"` |  | yes |
| `Set_Trigger_Link_TDC` | `TRIG:LINK "TDC"` |  | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_HOLD` | `TRIG:SOUR HOLD` |  | yes |
| `Set_Trigger_Source_LINK` | `TRIG:SOUR LINK` |  | yes |
| `Set_Trigger_Source_TTLT` | `TRIG:SOUR TTLT` |  | yes |
| `Set_Trigger_Start_Link` | `TRIG:STAR:LINK "<value>"` | enum | yes |
| `Set_Trigger_Start_Link_CC` | `TRIG:STAR:LINK "CC"` |  | yes |
| `Set_Trigger_Start_Link_CV` | `TRIG:STAR:LINK "CV"` |  | yes |
| `Set_Trigger_Start_Link_ESB` | `TRIG:STAR:LINK "ESB"` |  | yes |
| `Set_Trigger_Start_Link_LSC` | `TRIG:STAR:LINK "LSC"` |  | yes |
| `Set_Trigger_Start_Link_MAV` | `TRIG:STAR:LINK "MAV"` |  | yes |
| `Set_Trigger_Start_Link_OFF` | `TRIG:STAR:LINK "OFF"` |  | yes |
| `Set_Trigger_Start_Link_OPC` | `TRIG:STAR:LINK "OPC"` |  | yes |
| `Set_Trigger_Start_Link_OPER` | `TRIG:STAR:LINK "OPER"` |  | yes |
| `Set_Trigger_Start_Link_QUES` | `TRIG:STAR:LINK "QUES"` |  | yes |
| `Set_Trigger_Start_Link_RQS` | `TRIG:STAR:LINK "RQS"` |  | yes |
| `Set_Trigger_Start_Link_RTG` | `TRIG:STAR:LINK "RTG"` |  | yes |
| `Set_Trigger_Start_Link_STC` | `TRIG:STAR:LINK "STC"` |  | yes |
| `Set_Trigger_Start_Link_STS` | `TRIG:STAR:LINK "STS"` |  | yes |
| `Set_Trigger_Start_Link_SUM3` | `TRIG:STAR:LINK "SUM3"` |  | yes |
| `Set_Trigger_Start_Link_TDC` | `TRIG:STAR:LINK "TDC"` |  | yes |
| `Set_Trigger_Start_Delay` | `TRIGger:STARt:DELay <value>` | numeric | yes |
| `Set_Trigger_Start_Source` | `TRIGger:STARt:SOURce <value>` | enum | yes |
| `Set_Trigger_Start_Source_BUS` | `TRIGger:STARt:SOURce BUS` |  | yes |
| `Set_Trigger_Start_Source_EXT` | `TRIGger:STARt:SOURce EXT` |  | yes |
| `Set_Trigger_Start_Source_HOLD` | `TRIGger:STARt:SOURce HOLD` |  | yes |
| `Set_Trigger_Start_Source_LINK` | `TRIGger:STARt:SOURce LINK` |  | yes |
| `Set_Trigger_Start_Source_TTLT` | `TRIGger:STARt:SOURce TTLT` |  | yes |
| `Set_Voltage` | `VOLT <value>` | numeric |  |
| `Set_Voltage_Alc_Source` | `VOLT:ALC:SOUR <value>` | enum | yes |
| `Set_Voltage_Sense_Source` | `VOLT:SENS:SOUR <value>` | enum | yes |
| `Set_Voltage_Trigger` | `VOLT:TRIG <value>` | numeric | yes |

### do (65)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Reset_Module` | `*RST` |  | yes |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Calibrate_Aut` | `CAL:AUT` |  | yes |
| `Do_Calibrate_Current` | `CAL:CURR` |  | yes |
| `Do_Calibrate_Current_Data` | `CAL:CURR:DATA` |  | yes |
| `Do_Calibrate_Current_Level` | `CAL:CURR:LEV` |  | yes |
| `Do_Calibrate_Passcode` | `CAL:PASS` |  | yes |
| `Do_Calibrate_Sav` | `CAL:SAV` |  | yes |
| `Do_Calibrate_Voltage` | `CAL:VOLT` |  | yes |
| `Do_Calibrate_Voltage_Data` | `CAL:VOLT:DATA` |  | yes |
| `Do_Calibrate_Voltage_Level` | `CAL:VOLT:LEV` |  | yes |
| `Do_Calibrate_Voltage_Protection` | `CAL:VOLT:PROT` |  | yes |
| `Do_Current_Immediate` | `CURR:IMM` |  | yes |
| `Do_Current_Level` | `CURR:LEV` |  | yes |
| `Do_Current_Level_Immediate` | `CURR:LEV:IMM` |  | yes |
| `Do_Current_Level_Trigger` | `CURR:LEV:TRIG` |  | yes |
| `Do_Current_List` | `CURR:LIST` |  | yes |
| `Do_Current_Mode` | `CURR:MODE` |  | yes |
| `Do_Current_Mode_List` | `CURR:MODE:LIST` |  | yes |
| `Do_Current_Protection` | `CURRent:PROTection` |  | yes |
| `Do_Display_Status` | `DISP:STAT` |  | yes |
| `Do_Immediate_Amplitude` | `:IMMediate:AMPLitude` |  | yes |
| `Do_Initiate_Immediate` | `INIT:IMM` |  | yes |
| `Select_Channel` | `INST:NSEL <chan>` |  | yes |
| `Do_List_Count` | `LIST:COUN` |  | yes |
| `Do_List_Current` | `LIST:CURR` |  | yes |
| `Do_List_Dwel` | `LIST:DWEL` |  | yes |
| `Do_List_Step` | `LIST:STEP` |  | yes |
| `Do_List_Voltage` | `LIST:VOLT` |  | yes |
| `Output_OFF` | `OUTP OFF` |  |  |
| `S1_OFF` | `OUTP OFF` |  | yes |
| `Output_ON` | `OUTP ON` |  |  |
| `S1_ON` | `OUTP ON` |  | yes |
| `Do_Output_Dfi` | `OUTP:DFI` |  | yes |
| `Do_Output_Protection` | `OUTP:PROT` |  | yes |
| `Clear_Protection` | `OUTP:PROT:CLE` |  | yes |
| `Do_Output_Ttltrg` | `OUTP:TTLT` |  | yes |
| `Do_Protection_Clear` | `OUTPut:PROTection:CLEar` |  | yes |
| `Do_Source_Voltage_Level_Immediate_Amplitude` | `SOUR:VOLT:LEV:IMM:AMPL` |  | yes |
| `Do_Source_Current_Level` | `SOURce:CURRent:LEVel` |  | yes |
| `Do_Source_Current_Level_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_Currlev_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_List` | `SOURce:LIST` |  | yes |
| `Do_Source_List_Current` | `SOURce:LIST:CURRent` |  | yes |
| `Do_Source_List_Voltage` | `SOURce:LIST:VOLTage` |  | yes |
| `Do_Source_Voltage_Level` | `SOURce:VOLTage:LEVel` |  | yes |
| `Do_Source_Voltage_Level_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltlev_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltage_Protection` | `SOURce:VOLTage:PROTection` |  | yes |
| `Do_Status_Pre` | `STAT:PRE` |  | yes |
| `Do_Trigger_Immediate` | `TRIG:IMM` |  | yes |
| `Do_Trigger_Start_Immediate` | `TRIGger:STARt:IMMediate` |  | yes |
| `Do_Ttltrg_Link` | `TTLT:LINK` |  | yes |
| `Do_Voltage_Immediate` | `VOLT:IMM` |  | yes |
| `Do_Voltage_Level` | `VOLT:LEV` |  | yes |
| `Do_Voltage_Level_Immediate` | `VOLT:LEV:IMM` |  | yes |
| `Do_Voltage_Level_Trigger` | `VOLT:LEV:TRIG` |  | yes |
| `Do_Voltage_List` | `VOLT:LIST` |  | yes |
| `Do_Voltage_Mode` | `VOLT:MODE` |  | yes |
| `Do_Voltage_Protection_Level` | `VOLT:PROT:LEV` |  | yes |
| `Do_Voltage_Tiug` | `VOLT:TIUG` |  | yes |

### rig (4)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_S1_Levels` | `VOLT <volt>;:CURR <curr>` | numeric | yes |
| `Set_Levels` | `VOLT <voltage>;:CURR <current>` | numeric |  |
| `Set_Voltage_Current` | `VOLT <voltage>;:CURR <current>` | integer | yes |
| `Set_Protection` | `VOLT:PROT <ovp_level>;:CURR:PROT:STAT <ocp_state>` | integer | yes |

### nab (73)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Opt` | `*OPT?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Calibrate_Status` | `CALibrate:STATe?` |  | yes |
| `Get_Current_Trigger` | `CURR:TRIG?` |  | yes |
| `Get_Display_Window_Status` | `DISPlay:WINDow:STAT?` |  | yes |
| `Get_Immediate_Amplitude` | `:IMMediate:AMPlitude?` |  | yes |
| `Get_Initiate_Continuous` | `INITiate:CONTinuous?` |  | yes |
| `Get_List_Current_Points` | `LIST:CURR:POIN?` |  | yes |
| `Get_List_Dwel_Points` | `LIST:DWEL:POIN?` |  | yes |
| `Get_List_Voltage_Points` | `LIST:VOLT:POIN?` |  | yes |
| `Get_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  |  |
| `Read_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  | yes |
| `Get_Output_Relay_Status` | `OUTP:REL:STAT?` |  | yes |
| `Get_Output_Relay` | `OUTP:REL?` |  | yes |
| `Get_Output_Ttltrg_Link` | `OUTP:TTLT:LINK?` |  | yes |
| `Get_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR?` |  | yes |
| `Get_Output_Ttltrg_Status` | `OUTP:TTLT:STAT?` |  | yes |
| `Get_Output_Dfi_Link` | `OUTPut:DFI:LINK?` |  | yes |
| `Get_Output_Dfi_Source` | `OUTPut:DFI:SOUR?` |  | yes |
| `Get_Output_Dfi_Status` | `OUTPut:DFI:STATe?` |  | yes |
| `Get_Output_Protection_Delay` | `OUTPut:PROTection:DELay?` |  | yes |
| `Get_Output_Relay_Polarity` | `OUTPut:RELay:POLarity?` |  | yes |
| `Get_Output_Status` | `OUTPut:STATe?` |  | yes |
| `Get_Questionable_Event` | `QUES:EVEN?` |  | yes |
| `Get_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL?` |  | yes |
| `Get_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_List_Dwel_Points` | `SOUR:LIST:DWEL:POIN?` |  | yes |
| `Get_Source_List_Dwel` | `SOUR:LIST:DWEL?` |  | yes |
| `Get_Source_List_Step` | `SOUR:LIST:STEP?` |  | yes |
| `Get_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV?` |  | yes |
| `Get_Source_Voltage_Sense` | `SOUR:VOLT:SENS?` |  | yes |
| `Get_Source_Current_Mode` | `SOURce:CURRent:MODE?` |  | yes |
| `Get_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe?` |  | yes |
| `Get_Source_List_Count` | `SOURce:LIST:COUNt?` |  | yes |
| `Get_Source_List_Current_Points` | `SOURce:LIST:CURRent:POINts?` |  | yes |
| `Get_Source_List_Dwfl_Points` | `SOURce:LIST:DWFL1:POINts?` |  | yes |
| `Get_Source_List_Voltage_Points` | `SOURce:LIST:VOLTage:POINts?` |  | yes |
| `Get_Source_Voltage_Mode` | `SOURce:VOLTage:MODE?` |  | yes |
| `Get_Source_Voltage_Sense_Source` | `SOURce:VOLTage:SENSe:SOURce?` |  | yes |
| `Get_Souri_Voltage_Level_Immediate_Amplitude` | `SOURI:VOLT:LEV:IMM:AMPL?` |  | yes |
| `Get_Status_Operation_Condition` | `STAT:OPER:COND?` |  | yes |
| `Get_Status_Operation_Enable` | `STAT:OPER:ENAB?` |  | yes |
| `Get_Status_Operation_Event` | `STAT:OPER:EVEN?` |  | yes |
| `Get_Status_Operation_Ntransition` | `STAT:OPER:NTR?` |  | yes |
| `Get_Status_Operation_Ptransition` | `STAT:OPER:PTR?` |  | yes |
| `Get_Status_Operation` | `STAT:OPER?` |  | yes |
| `Questionable_Condition` | `STAT:QUES:COND?` |  |  |
| `Get_Status_Questionable_Enable` | `STAT:QUES:ENAB?` |  | yes |
| `Get_Status_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_Status_Questionable` | `STAT:QUES?` |  | yes |
| `Get_Status_Questionable_Ntransition` | `STATus:QUEStionable:NTRansition?` |  | yes |
| `Get_Status_Questionable_Ptransition` | `STATus:QUEStionable:PTRansitiion?` |  | yes |
| `Read_Error` | `SYST:ERR?` |  |  |
| `Get_System_Version` | `SYST:VERS?` |  | yes |
| `Get_Trigger_Delay` | `TRIG:DEL?` |  | yes |
| `Get_Trigger_Link` | `TRIG:LINK?` |  | yes |
| `Get_Trigger_Source` | `TRIG:SOUR?` |  | yes |
| `Get_Trigger_Start_Delay` | `TRIGger:STARt:DELay?` |  | yes |
| `Get_Trigger_Start_Link` | `TRIGger:STARt:LINK?` |  | yes |
| `Get_Trigger_Start_Source` | `TRIGger:STARt:SOURce?` |  | yes |
| `Get_Voltage_Alc_Source` | `VOLT:ALC:SOUR?` |  | yes |
| `Get_Voltage_Protection` | `VOLT:PROT?` |  | yes |
| `Get_Voltage_Sense_Source` | `VOLT:SENS:SOUR?` |  | yes |
| `Get_Voltage_Trigger` | `VOLT:TRIG?` |  | yes |
| `module_settings` | `VOLT?;:CURR?;:OUTP?;:MEAS:VOLT?;:MEAS:CURR?;:STAT:OPER:COND?` |  |  |

## `66103A/66103A.komand` — 66103A


### set (151)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Calibrate_Status` | `CAL:STAT <value>` | bool | yes |
| `Set_Calibrate_Status_OFF` | `CAL:STAT OFF` |  | yes |
| `Set_Calibrate_Status_ON` | `CAL:STAT ON` |  | yes |
| `Set_Current` | `CURR <value>` | numeric |  |
| `Set_Current_Trigger` | `CURR:TRIG <value>` | numeric | yes |
| `Set_Display_Window_Status` | `DISP:WIND:STAT <value>` | bool | yes |
| `Set_Display_Window_Status_OFF` | `DISP:WIND:STAT OFF` |  | yes |
| `Set_Display_Window_Status_ON` | `DISP:WIND:STAT ON` |  | yes |
| `Set_Initiate_Continuous` | `INIT:CONT <value>` | bool | yes |
| `Set_Initiate_Continuous_OFF` | `INIT:CONT OFF` |  | yes |
| `Set_Initiate_Continuous_ON` | `INIT:CONT ON` |  | yes |
| `Set_Output` | `OUTP <state>` | bool |  |
| `Set_Output_OFF` | `OUTP OFF` |  | yes |
| `Set_Output_ON` | `OUTP ON` |  | yes |
| `Set_Output_Dfi_Link` | `OUTP:DFI:LINK "<value>"` | enum | yes |
| `Set_Output_Dfi_Link_CC` | `OUTP:DFI:LINK "CC"` |  | yes |
| `Set_Output_Dfi_Link_CV` | `OUTP:DFI:LINK "CV"` |  | yes |
| `Set_Output_Dfi_Link_ESB` | `OUTP:DFI:LINK "ESB"` |  | yes |
| `Set_Output_Dfi_Link_MAV` | `OUTP:DFI:LINK "MAV"` |  | yes |
| `Set_Output_Dfi_Link_OFF` | `OUTP:DFI:LINK "OFF"` |  | yes |
| `Set_Output_Dfi_Link_OPC` | `OUTP:DFI:LINK "OPC"` |  | yes |
| `Set_Output_Dfi_Link_OPER` | `OUTP:DFI:LINK "OPER"` |  | yes |
| `Set_Output_Dfi_Link_QUES` | `OUTP:DFI:LINK "QUES"` |  | yes |
| `Set_Output_Dfi_Link_RQS` | `OUTP:DFI:LINK "RQS"` |  | yes |
| `Set_Output_Dfi_Link_SUM3` | `OUTP:DFI:LINK "SUM3"` |  | yes |
| `Set_Output_Dfi_Source` | `OUTP:DFI:SOUR <value>` | enum | yes |
| `Set_Output_Dfi_Source_LINK` | `OUTP:DFI:SOUR LINK` |  | yes |
| `Set_Output_Dfi_Status` | `OUTP:DFI:STAT <value>` | bool | yes |
| `Set_Output_Dfi_Status_OFF` | `OUTP:DFI:STAT OFF` |  | yes |
| `Set_Output_Dfi_Status_ON` | `OUTP:DFI:STAT ON` |  | yes |
| `Set_Output_Protection_Delay` | `OUTP:PROT:DEL <value>` | numeric | yes |
| `Set_Output_Relay` | `OUTP:REL <value>` | bool | yes |
| `Set_Output_Relay_OFF` | `OUTP:REL OFF` |  | yes |
| `Set_Output_Relay_ON` | `OUTP:REL ON` |  | yes |
| `Set_Output_Relay_Polarity` | `OUTP:REL:POL <value>` | enum | yes |
| `Set_Output_Relay_Polarity_NORM` | `OUTP:REL:POL NORM` |  | yes |
| `Set_Output_Relay_Polarity_REV` | `OUTP:REL:POL REV` |  | yes |
| `Set_Output_Relay_Status` | `OUTP:REL:STAT <value>` | bool | yes |
| `Set_Output_Relay_Status_OFF` | `OUTP:REL:STAT OFF` |  | yes |
| `Set_Output_Relay_Status_ON` | `OUTP:REL:STAT ON` |  | yes |
| `Set_Output_Status` | `OUTP:STAT <value>` | bool | yes |
| `Set_Output_Status_OFF` | `OUTP:STAT OFF` |  | yes |
| `Set_Output_Status_ON` | `OUTP:STAT ON` |  | yes |
| `Set_Output_Ttltrg_Link` | `OUTP:TTLT:LINK "<value>"` | enum | yes |
| `Set_Output_Ttltrg_Link_CC` | `OUTP:TTLT:LINK "CC"` |  | yes |
| `Set_Output_Ttltrg_Link_CV` | `OUTP:TTLT:LINK "CV"` |  | yes |
| `Set_Output_Ttltrg_Link_ESB` | `OUTP:TTLT:LINK "ESB"` |  | yes |
| `Set_Output_Ttltrg_Link_LSC` | `OUTP:TTLT:LINK "LSC"` |  | yes |
| `Set_Output_Ttltrg_Link_MAV` | `OUTP:TTLT:LINK "MAV"` |  | yes |
| `Set_Output_Ttltrg_Link_OFF` | `OUTP:TTLT:LINK "OFF"` |  | yes |
| `Set_Output_Ttltrg_Link_OPC` | `OUTP:TTLT:LINK "OPC"` |  | yes |
| `Set_Output_Ttltrg_Link_OPER` | `OUTP:TTLT:LINK "OPER"` |  | yes |
| `Set_Output_Ttltrg_Link_QUES` | `OUTP:TTLT:LINK "QUES"` |  | yes |
| `Set_Output_Ttltrg_Link_RQS` | `OUTP:TTLT:LINK "RQS"` |  | yes |
| `Set_Output_Ttltrg_Link_RTG` | `OUTP:TTLT:LINK "RTG"` |  | yes |
| `Set_Output_Ttltrg_Link_STC` | `OUTP:TTLT:LINK "STC"` |  | yes |
| `Set_Output_Ttltrg_Link_STS` | `OUTP:TTLT:LINK "STS"` |  | yes |
| `Set_Output_Ttltrg_Link_SUM3` | `OUTP:TTLT:LINK "SUM3"` |  | yes |
| `Set_Output_Ttltrg_Link_TDC` | `OUTP:TTLT:LINK "TDC"` |  | yes |
| `Set_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR <value>` | enum | yes |
| `Set_Output_Ttltrg_Source_BUS` | `OUTP:TTLT:SOUR BUS` |  | yes |
| `Set_Output_Ttltrg_Source_EXT` | `OUTP:TTLT:SOUR EXT` |  | yes |
| `Set_Output_Ttltrg_Source_HOLD` | `OUTP:TTLT:SOUR HOLD` |  | yes |
| `Set_Output_Ttltrg_Source_LINK` | `OUTP:TTLT:SOUR LINK` |  | yes |
| `Set_Output_Ttltrg_Status` | `OUTP:TTLT:STAT <value>` | bool | yes |
| `Set_Output_Ttltrg_Status_OFF` | `OUTP:TTLT:STAT OFF` |  | yes |
| `Set_Output_Ttltrg_Status_ON` | `OUTP:TTLT:STAT ON` |  | yes |
| `Set_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL <value>` | numeric | yes |
| `Set_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_List_Step` | `SOUR:LIST:STEP <value>` | enum | yes |
| `Set_Source_List_Step_AUTO` | `SOUR:LIST:STEP AUTO` |  | yes |
| `Set_Source_List_Step_ONCE` | `SOUR:LIST:STEP ONCE` |  | yes |
| `Set_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV <value>` | numeric | yes |
| `Set_Source_Current_Mode` | `SOURce:CURRent:MODE <value>` | enum | yes |
| `Set_Source_Current_Mode_FIX` | `SOURce:CURRent:MODE FIX` |  | yes |
| `Set_Source_Current_Mode_LIST` | `SOURce:CURRent:MODE LIST` |  | yes |
| `Set_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe <value>` | bool | yes |
| `Set_Source_Current_Protection_Status_OFF` | `SOURce:CURRent:PROTection:STATe OFF` |  | yes |
| `Set_Source_Current_Protection_Status_ON` | `SOURce:CURRent:PROTection:STATe ON` |  | yes |
| `Set_Source_List_Count` | `SOURce:LIST:COUNt <value>` | integer | yes |
| `Set_Source_List_Dwel` | `SOURce:LIST:DWEL<chan> <value>` | integer | yes |
| `Set_Source_Voltage_Mode` | `SOURce:VOLTage:MODE <value>` | enum | yes |
| `Set_Source_Voltage_Mode_FIX` | `SOURce:VOLTage:MODE FIX` |  | yes |
| `Set_Source_Voltage_Mode_LIST` | `SOURce:VOLTage:MODE LIST` |  | yes |
| `Set_Status_Operation` | `STAT:OPER <value>` | enum | yes |
| `Set_Status_Operation_Enable` | `STAT:OPER:ENAB <value>` | integer | yes |
| `Set_Status_Operation_Event` | `STAT:OPER:EVEN <value>` | integer | yes |
| `Set_Status_Operation_Ntransition` | `STAT:OPER:NTR <value>` | integer | yes |
| `Set_Status_Operation_Ptransition` | `STAT:OPER:PTR <value>` | integer | yes |
| `Set_Status_Questionable` | `STAT:QUES <value>` | unknown | yes |
| `Set_Status_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Status_Questionable_Ntransition` | `STAT:QUES:NTR <value>` | integer | yes |
| `Set_Status_Questionable_Ptransition` | `STAT:QUES:PTR <value>` | integer | yes |
| `Set_Trigger_Delay` | `TRIG:DEL <value>` | numeric | yes |
| `Set_Trigger_Link` | `TRIG:LINK "<value>"` | enum | yes |
| `Set_Trigger_Link_CC` | `TRIG:LINK "CC"` |  | yes |
| `Set_Trigger_Link_CV` | `TRIG:LINK "CV"` |  | yes |
| `Set_Trigger_Link_ESB` | `TRIG:LINK "ESB"` |  | yes |
| `Set_Trigger_Link_LSC` | `TRIG:LINK "LSC"` |  | yes |
| `Set_Trigger_Link_MAV` | `TRIG:LINK "MAV"` |  | yes |
| `Set_Trigger_Link_OFF` | `TRIG:LINK "OFF"` |  | yes |
| `Set_Trigger_Link_OPC` | `TRIG:LINK "OPC"` |  | yes |
| `Set_Trigger_Link_OPER` | `TRIG:LINK "OPER"` |  | yes |
| `Set_Trigger_Link_QUES` | `TRIG:LINK "QUES"` |  | yes |
| `Set_Trigger_Link_RQS` | `TRIG:LINK "RQS"` |  | yes |
| `Set_Trigger_Link_RTG` | `TRIG:LINK "RTG"` |  | yes |
| `Set_Trigger_Link_STC` | `TRIG:LINK "STC"` |  | yes |
| `Set_Trigger_Link_STS` | `TRIG:LINK "STS"` |  | yes |
| `Set_Trigger_Link_SUM3` | `TRIG:LINK "SUM3"` |  | yes |
| `Set_Trigger_Link_TDC` | `TRIG:LINK "TDC"` |  | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_HOLD` | `TRIG:SOUR HOLD` |  | yes |
| `Set_Trigger_Source_LINK` | `TRIG:SOUR LINK` |  | yes |
| `Set_Trigger_Source_TTLT` | `TRIG:SOUR TTLT` |  | yes |
| `Set_Trigger_Start_Link` | `TRIG:STAR:LINK "<value>"` | enum | yes |
| `Set_Trigger_Start_Link_CC` | `TRIG:STAR:LINK "CC"` |  | yes |
| `Set_Trigger_Start_Link_CV` | `TRIG:STAR:LINK "CV"` |  | yes |
| `Set_Trigger_Start_Link_ESB` | `TRIG:STAR:LINK "ESB"` |  | yes |
| `Set_Trigger_Start_Link_LSC` | `TRIG:STAR:LINK "LSC"` |  | yes |
| `Set_Trigger_Start_Link_MAV` | `TRIG:STAR:LINK "MAV"` |  | yes |
| `Set_Trigger_Start_Link_OFF` | `TRIG:STAR:LINK "OFF"` |  | yes |
| `Set_Trigger_Start_Link_OPC` | `TRIG:STAR:LINK "OPC"` |  | yes |
| `Set_Trigger_Start_Link_OPER` | `TRIG:STAR:LINK "OPER"` |  | yes |
| `Set_Trigger_Start_Link_QUES` | `TRIG:STAR:LINK "QUES"` |  | yes |
| `Set_Trigger_Start_Link_RQS` | `TRIG:STAR:LINK "RQS"` |  | yes |
| `Set_Trigger_Start_Link_RTG` | `TRIG:STAR:LINK "RTG"` |  | yes |
| `Set_Trigger_Start_Link_STC` | `TRIG:STAR:LINK "STC"` |  | yes |
| `Set_Trigger_Start_Link_STS` | `TRIG:STAR:LINK "STS"` |  | yes |
| `Set_Trigger_Start_Link_SUM3` | `TRIG:STAR:LINK "SUM3"` |  | yes |
| `Set_Trigger_Start_Link_TDC` | `TRIG:STAR:LINK "TDC"` |  | yes |
| `Set_Trigger_Start_Delay` | `TRIGger:STARt:DELay <value>` | numeric | yes |
| `Set_Trigger_Start_Source` | `TRIGger:STARt:SOURce <value>` | enum | yes |
| `Set_Trigger_Start_Source_BUS` | `TRIGger:STARt:SOURce BUS` |  | yes |
| `Set_Trigger_Start_Source_EXT` | `TRIGger:STARt:SOURce EXT` |  | yes |
| `Set_Trigger_Start_Source_HOLD` | `TRIGger:STARt:SOURce HOLD` |  | yes |
| `Set_Trigger_Start_Source_LINK` | `TRIGger:STARt:SOURce LINK` |  | yes |
| `Set_Trigger_Start_Source_TTLT` | `TRIGger:STARt:SOURce TTLT` |  | yes |
| `Set_Voltage` | `VOLT <value>` | numeric |  |
| `Set_Voltage_Alc_Source` | `VOLT:ALC:SOUR <value>` | enum | yes |
| `Set_Voltage_Sense_Source` | `VOLT:SENS:SOUR <value>` | enum | yes |
| `Set_Voltage_Trigger` | `VOLT:TRIG <value>` | numeric | yes |

### do (65)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Reset_Module` | `*RST` |  | yes |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Calibrate_Aut` | `CAL:AUT` |  | yes |
| `Do_Calibrate_Current` | `CAL:CURR` |  | yes |
| `Do_Calibrate_Current_Data` | `CAL:CURR:DATA` |  | yes |
| `Do_Calibrate_Current_Level` | `CAL:CURR:LEV` |  | yes |
| `Do_Calibrate_Passcode` | `CAL:PASS` |  | yes |
| `Do_Calibrate_Sav` | `CAL:SAV` |  | yes |
| `Do_Calibrate_Voltage` | `CAL:VOLT` |  | yes |
| `Do_Calibrate_Voltage_Data` | `CAL:VOLT:DATA` |  | yes |
| `Do_Calibrate_Voltage_Level` | `CAL:VOLT:LEV` |  | yes |
| `Do_Calibrate_Voltage_Protection` | `CAL:VOLT:PROT` |  | yes |
| `Do_Current_Immediate` | `CURR:IMM` |  | yes |
| `Do_Current_Level` | `CURR:LEV` |  | yes |
| `Do_Current_Level_Immediate` | `CURR:LEV:IMM` |  | yes |
| `Do_Current_Level_Trigger` | `CURR:LEV:TRIG` |  | yes |
| `Do_Current_List` | `CURR:LIST` |  | yes |
| `Do_Current_Mode` | `CURR:MODE` |  | yes |
| `Do_Current_Mode_List` | `CURR:MODE:LIST` |  | yes |
| `Do_Current_Protection` | `CURRent:PROTection` |  | yes |
| `Do_Display_Status` | `DISP:STAT` |  | yes |
| `Do_Immediate_Amplitude` | `:IMMediate:AMPLitude` |  | yes |
| `Do_Initiate_Immediate` | `INIT:IMM` |  | yes |
| `Select_Channel` | `INST:NSEL <chan>` |  | yes |
| `Do_List_Count` | `LIST:COUN` |  | yes |
| `Do_List_Current` | `LIST:CURR` |  | yes |
| `Do_List_Dwel` | `LIST:DWEL` |  | yes |
| `Do_List_Step` | `LIST:STEP` |  | yes |
| `Do_List_Voltage` | `LIST:VOLT` |  | yes |
| `Output_OFF` | `OUTP OFF` |  |  |
| `S1_OFF` | `OUTP OFF` |  | yes |
| `Output_ON` | `OUTP ON` |  |  |
| `S1_ON` | `OUTP ON` |  | yes |
| `Do_Output_Dfi` | `OUTP:DFI` |  | yes |
| `Do_Output_Protection` | `OUTP:PROT` |  | yes |
| `Clear_Protection` | `OUTP:PROT:CLE` |  | yes |
| `Do_Output_Ttltrg` | `OUTP:TTLT` |  | yes |
| `Do_Protection_Clear` | `OUTPut:PROTection:CLEar` |  | yes |
| `Do_Source_Voltage_Level_Immediate_Amplitude` | `SOUR:VOLT:LEV:IMM:AMPL` |  | yes |
| `Do_Source_Current_Level` | `SOURce:CURRent:LEVel` |  | yes |
| `Do_Source_Current_Level_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_Currlev_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_List` | `SOURce:LIST` |  | yes |
| `Do_Source_List_Current` | `SOURce:LIST:CURRent` |  | yes |
| `Do_Source_List_Voltage` | `SOURce:LIST:VOLTage` |  | yes |
| `Do_Source_Voltage_Level` | `SOURce:VOLTage:LEVel` |  | yes |
| `Do_Source_Voltage_Level_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltlev_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltage_Protection` | `SOURce:VOLTage:PROTection` |  | yes |
| `Do_Status_Pre` | `STAT:PRE` |  | yes |
| `Do_Trigger_Immediate` | `TRIG:IMM` |  | yes |
| `Do_Trigger_Start_Immediate` | `TRIGger:STARt:IMMediate` |  | yes |
| `Do_Ttltrg_Link` | `TTLT:LINK` |  | yes |
| `Do_Voltage_Immediate` | `VOLT:IMM` |  | yes |
| `Do_Voltage_Level` | `VOLT:LEV` |  | yes |
| `Do_Voltage_Level_Immediate` | `VOLT:LEV:IMM` |  | yes |
| `Do_Voltage_Level_Trigger` | `VOLT:LEV:TRIG` |  | yes |
| `Do_Voltage_List` | `VOLT:LIST` |  | yes |
| `Do_Voltage_Mode` | `VOLT:MODE` |  | yes |
| `Do_Voltage_Protection_Level` | `VOLT:PROT:LEV` |  | yes |
| `Do_Voltage_Tiug` | `VOLT:TIUG` |  | yes |

### rig (4)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_S1_Levels` | `VOLT <volt>;:CURR <curr>` | numeric | yes |
| `Set_Levels` | `VOLT <voltage>;:CURR <current>` | numeric |  |
| `Set_Voltage_Current` | `VOLT <voltage>;:CURR <current>` | integer | yes |
| `Set_Protection` | `VOLT:PROT <ovp_level>;:CURR:PROT:STAT <ocp_state>` | integer | yes |

### nab (73)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Opt` | `*OPT?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Calibrate_Status` | `CALibrate:STATe?` |  | yes |
| `Get_Current_Trigger` | `CURR:TRIG?` |  | yes |
| `Get_Display_Window_Status` | `DISPlay:WINDow:STAT?` |  | yes |
| `Get_Immediate_Amplitude` | `:IMMediate:AMPlitude?` |  | yes |
| `Get_Initiate_Continuous` | `INITiate:CONTinuous?` |  | yes |
| `Get_List_Current_Points` | `LIST:CURR:POIN?` |  | yes |
| `Get_List_Dwel_Points` | `LIST:DWEL:POIN?` |  | yes |
| `Get_List_Voltage_Points` | `LIST:VOLT:POIN?` |  | yes |
| `Get_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  |  |
| `Read_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  | yes |
| `Get_Output_Relay_Status` | `OUTP:REL:STAT?` |  | yes |
| `Get_Output_Relay` | `OUTP:REL?` |  | yes |
| `Get_Output_Ttltrg_Link` | `OUTP:TTLT:LINK?` |  | yes |
| `Get_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR?` |  | yes |
| `Get_Output_Ttltrg_Status` | `OUTP:TTLT:STAT?` |  | yes |
| `Get_Output_Dfi_Link` | `OUTPut:DFI:LINK?` |  | yes |
| `Get_Output_Dfi_Source` | `OUTPut:DFI:SOUR?` |  | yes |
| `Get_Output_Dfi_Status` | `OUTPut:DFI:STATe?` |  | yes |
| `Get_Output_Protection_Delay` | `OUTPut:PROTection:DELay?` |  | yes |
| `Get_Output_Relay_Polarity` | `OUTPut:RELay:POLarity?` |  | yes |
| `Get_Output_Status` | `OUTPut:STATe?` |  | yes |
| `Get_Questionable_Event` | `QUES:EVEN?` |  | yes |
| `Get_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL?` |  | yes |
| `Get_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_List_Dwel_Points` | `SOUR:LIST:DWEL:POIN?` |  | yes |
| `Get_Source_List_Dwel` | `SOUR:LIST:DWEL?` |  | yes |
| `Get_Source_List_Step` | `SOUR:LIST:STEP?` |  | yes |
| `Get_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV?` |  | yes |
| `Get_Source_Voltage_Sense` | `SOUR:VOLT:SENS?` |  | yes |
| `Get_Source_Current_Mode` | `SOURce:CURRent:MODE?` |  | yes |
| `Get_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe?` |  | yes |
| `Get_Source_List_Count` | `SOURce:LIST:COUNt?` |  | yes |
| `Get_Source_List_Current_Points` | `SOURce:LIST:CURRent:POINts?` |  | yes |
| `Get_Source_List_Dwfl_Points` | `SOURce:LIST:DWFL1:POINts?` |  | yes |
| `Get_Source_List_Voltage_Points` | `SOURce:LIST:VOLTage:POINts?` |  | yes |
| `Get_Source_Voltage_Mode` | `SOURce:VOLTage:MODE?` |  | yes |
| `Get_Source_Voltage_Sense_Source` | `SOURce:VOLTage:SENSe:SOURce?` |  | yes |
| `Get_Souri_Voltage_Level_Immediate_Amplitude` | `SOURI:VOLT:LEV:IMM:AMPL?` |  | yes |
| `Get_Status_Operation_Condition` | `STAT:OPER:COND?` |  | yes |
| `Get_Status_Operation_Enable` | `STAT:OPER:ENAB?` |  | yes |
| `Get_Status_Operation_Event` | `STAT:OPER:EVEN?` |  | yes |
| `Get_Status_Operation_Ntransition` | `STAT:OPER:NTR?` |  | yes |
| `Get_Status_Operation_Ptransition` | `STAT:OPER:PTR?` |  | yes |
| `Get_Status_Operation` | `STAT:OPER?` |  | yes |
| `Questionable_Condition` | `STAT:QUES:COND?` |  |  |
| `Get_Status_Questionable_Enable` | `STAT:QUES:ENAB?` |  | yes |
| `Get_Status_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_Status_Questionable` | `STAT:QUES?` |  | yes |
| `Get_Status_Questionable_Ntransition` | `STATus:QUEStionable:NTRansition?` |  | yes |
| `Get_Status_Questionable_Ptransition` | `STATus:QUEStionable:PTRansitiion?` |  | yes |
| `Read_Error` | `SYST:ERR?` |  |  |
| `Get_System_Version` | `SYST:VERS?` |  | yes |
| `Get_Trigger_Delay` | `TRIG:DEL?` |  | yes |
| `Get_Trigger_Link` | `TRIG:LINK?` |  | yes |
| `Get_Trigger_Source` | `TRIG:SOUR?` |  | yes |
| `Get_Trigger_Start_Delay` | `TRIGger:STARt:DELay?` |  | yes |
| `Get_Trigger_Start_Link` | `TRIGger:STARt:LINK?` |  | yes |
| `Get_Trigger_Start_Source` | `TRIGger:STARt:SOURce?` |  | yes |
| `Get_Voltage_Alc_Source` | `VOLT:ALC:SOUR?` |  | yes |
| `Get_Voltage_Protection` | `VOLT:PROT?` |  | yes |
| `Get_Voltage_Sense_Source` | `VOLT:SENS:SOUR?` |  | yes |
| `Get_Voltage_Trigger` | `VOLT:TRIG?` |  | yes |
| `module_settings` | `VOLT?;:CURR?;:OUTP?;:MEAS:VOLT?;:MEAS:CURR?;:STAT:OPER:COND?` |  |  |

## `66104A/66104A.komand` — 66104A


### set (152)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Calibrate_Status` | `CAL:STAT <value>` | bool | yes |
| `Set_Calibrate_Status_OFF` | `CAL:STAT OFF` |  | yes |
| `Set_Calibrate_Status_ON` | `CAL:STAT ON` |  | yes |
| `Set_Current` | `CURR <value>` | numeric |  |
| `Set_Current_Trigger` | `CURR:TRIG <value>` | numeric | yes |
| `Set_Display_Window_Status` | `DISP:WIND:STAT <value>` | bool | yes |
| `Set_Display_Window_Status_OFF` | `DISP:WIND:STAT OFF` |  | yes |
| `Set_Display_Window_Status_ON` | `DISP:WIND:STAT ON` |  | yes |
| `Set_Initiate_Continuous` | `INIT:CONT <value>` | bool | yes |
| `Set_Initiate_Continuous_OFF` | `INIT:CONT OFF` |  | yes |
| `Set_Initiate_Continuous_ON` | `INIT:CONT ON` |  | yes |
| `Set_List_Dwel_Points` | `LIST:DWEL:POIN <value>` | integer | yes |
| `Set_Output` | `OUTP <state>` | bool |  |
| `Set_Output_OFF` | `OUTP OFF` |  | yes |
| `Set_Output_ON` | `OUTP ON` |  | yes |
| `Set_Output_Dfi_Link` | `OUTP:DFI:LINK "<value>"` | enum | yes |
| `Set_Output_Dfi_Link_CC` | `OUTP:DFI:LINK "CC"` |  | yes |
| `Set_Output_Dfi_Link_CV` | `OUTP:DFI:LINK "CV"` |  | yes |
| `Set_Output_Dfi_Link_ESB` | `OUTP:DFI:LINK "ESB"` |  | yes |
| `Set_Output_Dfi_Link_MAV` | `OUTP:DFI:LINK "MAV"` |  | yes |
| `Set_Output_Dfi_Link_OFF` | `OUTP:DFI:LINK "OFF"` |  | yes |
| `Set_Output_Dfi_Link_OPC` | `OUTP:DFI:LINK "OPC"` |  | yes |
| `Set_Output_Dfi_Link_OPER` | `OUTP:DFI:LINK "OPER"` |  | yes |
| `Set_Output_Dfi_Link_QUES` | `OUTP:DFI:LINK "QUES"` |  | yes |
| `Set_Output_Dfi_Link_RQS` | `OUTP:DFI:LINK "RQS"` |  | yes |
| `Set_Output_Dfi_Link_SUM3` | `OUTP:DFI:LINK "SUM3"` |  | yes |
| `Set_Output_Dfi_Source` | `OUTP:DFI:SOUR <value>` | enum | yes |
| `Set_Output_Dfi_Source_LINK` | `OUTP:DFI:SOUR LINK` |  | yes |
| `Set_Output_Dfi_Status` | `OUTP:DFI:STAT <value>` | bool | yes |
| `Set_Output_Dfi_Status_OFF` | `OUTP:DFI:STAT OFF` |  | yes |
| `Set_Output_Dfi_Status_ON` | `OUTP:DFI:STAT ON` |  | yes |
| `Set_Output_Protection_Delay` | `OUTP:PROT:DEL <value>` | numeric | yes |
| `Set_Output_Relay` | `OUTP:REL <value>` | bool | yes |
| `Set_Output_Relay_OFF` | `OUTP:REL OFF` |  | yes |
| `Set_Output_Relay_ON` | `OUTP:REL ON` |  | yes |
| `Set_Output_Relay_Polarity` | `OUTP:REL:POL <value>` | enum | yes |
| `Set_Output_Relay_Polarity_NORM` | `OUTP:REL:POL NORM` |  | yes |
| `Set_Output_Relay_Polarity_REV` | `OUTP:REL:POL REV` |  | yes |
| `Set_Output_Relay_Status` | `OUTP:REL:STAT <value>` | bool | yes |
| `Set_Output_Relay_Status_OFF` | `OUTP:REL:STAT OFF` |  | yes |
| `Set_Output_Relay_Status_ON` | `OUTP:REL:STAT ON` |  | yes |
| `Set_Output_Status` | `OUTP:STAT <value>` | bool | yes |
| `Set_Output_Status_OFF` | `OUTP:STAT OFF` |  | yes |
| `Set_Output_Status_ON` | `OUTP:STAT ON` |  | yes |
| `Set_Output_Ttltrg_Link` | `OUTP:TTLT:LINK "<value>"` | enum | yes |
| `Set_Output_Ttltrg_Link_CC` | `OUTP:TTLT:LINK "CC"` |  | yes |
| `Set_Output_Ttltrg_Link_CV` | `OUTP:TTLT:LINK "CV"` |  | yes |
| `Set_Output_Ttltrg_Link_ESB` | `OUTP:TTLT:LINK "ESB"` |  | yes |
| `Set_Output_Ttltrg_Link_LSC` | `OUTP:TTLT:LINK "LSC"` |  | yes |
| `Set_Output_Ttltrg_Link_MAV` | `OUTP:TTLT:LINK "MAV"` |  | yes |
| `Set_Output_Ttltrg_Link_OFF` | `OUTP:TTLT:LINK "OFF"` |  | yes |
| `Set_Output_Ttltrg_Link_OPC` | `OUTP:TTLT:LINK "OPC"` |  | yes |
| `Set_Output_Ttltrg_Link_OPER` | `OUTP:TTLT:LINK "OPER"` |  | yes |
| `Set_Output_Ttltrg_Link_QUES` | `OUTP:TTLT:LINK "QUES"` |  | yes |
| `Set_Output_Ttltrg_Link_RQS` | `OUTP:TTLT:LINK "RQS"` |  | yes |
| `Set_Output_Ttltrg_Link_RTG` | `OUTP:TTLT:LINK "RTG"` |  | yes |
| `Set_Output_Ttltrg_Link_STC` | `OUTP:TTLT:LINK "STC"` |  | yes |
| `Set_Output_Ttltrg_Link_STS` | `OUTP:TTLT:LINK "STS"` |  | yes |
| `Set_Output_Ttltrg_Link_SUM3` | `OUTP:TTLT:LINK "SUM3"` |  | yes |
| `Set_Output_Ttltrg_Link_TDC` | `OUTP:TTLT:LINK "TDC"` |  | yes |
| `Set_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR <value>` | enum | yes |
| `Set_Output_Ttltrg_Source_BUS` | `OUTP:TTLT:SOUR BUS` |  | yes |
| `Set_Output_Ttltrg_Source_EXT` | `OUTP:TTLT:SOUR EXT` |  | yes |
| `Set_Output_Ttltrg_Source_HOLD` | `OUTP:TTLT:SOUR HOLD` |  | yes |
| `Set_Output_Ttltrg_Source_LINK` | `OUTP:TTLT:SOUR LINK` |  | yes |
| `Set_Output_Ttltrg_Status` | `OUTP:TTLT:STAT <value>` | bool | yes |
| `Set_Output_Ttltrg_Status_OFF` | `OUTP:TTLT:STAT OFF` |  | yes |
| `Set_Output_Ttltrg_Status_ON` | `OUTP:TTLT:STAT ON` |  | yes |
| `Set_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL <value>` | numeric | yes |
| `Set_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_List_Step` | `SOUR:LIST:STEP <value>` | enum | yes |
| `Set_Source_List_Step_AUTO` | `SOUR:LIST:STEP AUTO` |  | yes |
| `Set_Source_List_Step_ONCE` | `SOUR:LIST:STEP ONCE` |  | yes |
| `Set_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL <value>` | numeric | yes |
| `Set_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV <value>` | numeric | yes |
| `Set_Source_Current_Mode` | `SOURce:CURRent:MODE <value>` | enum | yes |
| `Set_Source_Current_Mode_FIX` | `SOURce:CURRent:MODE FIX` |  | yes |
| `Set_Source_Current_Mode_LIST` | `SOURce:CURRent:MODE LIST` |  | yes |
| `Set_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe <value>` | bool | yes |
| `Set_Source_Current_Protection_Status_OFF` | `SOURce:CURRent:PROTection:STATe OFF` |  | yes |
| `Set_Source_Current_Protection_Status_ON` | `SOURce:CURRent:PROTection:STATe ON` |  | yes |
| `Set_Source_List_Count` | `SOURce:LIST:COUNt <value>` | integer | yes |
| `Set_Source_List_Dwel` | `SOURce:LIST:DWEL<chan> <value>` | integer | yes |
| `Set_Source_Voltage_Mode` | `SOURce:VOLTage:MODE <value>` | enum | yes |
| `Set_Source_Voltage_Mode_FIX` | `SOURce:VOLTage:MODE FIX` |  | yes |
| `Set_Source_Voltage_Mode_LIST` | `SOURce:VOLTage:MODE LIST` |  | yes |
| `Set_Status_Operation` | `STAT:OPER <value>` | enum | yes |
| `Set_Status_Operation_Enable` | `STAT:OPER:ENAB <value>` | integer | yes |
| `Set_Status_Operation_Event` | `STAT:OPER:EVEN <value>` | integer | yes |
| `Set_Status_Operation_Ntransition` | `STAT:OPER:NTR <value>` | integer | yes |
| `Set_Status_Operation_Ptransition` | `STAT:OPER:PTR <value>` | integer | yes |
| `Set_Status_Questionable` | `STAT:QUES <value>` | unknown | yes |
| `Set_Status_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Status_Questionable_Ntransition` | `STAT:QUES:NTR <value>` | integer | yes |
| `Set_Status_Questionable_Ptransition` | `STAT:QUES:PTR <value>` | integer | yes |
| `Set_Trigger_Delay` | `TRIG:DEL <value>` | numeric | yes |
| `Set_Trigger_Link` | `TRIG:LINK "<value>"` | enum | yes |
| `Set_Trigger_Link_CC` | `TRIG:LINK "CC"` |  | yes |
| `Set_Trigger_Link_CV` | `TRIG:LINK "CV"` |  | yes |
| `Set_Trigger_Link_ESB` | `TRIG:LINK "ESB"` |  | yes |
| `Set_Trigger_Link_LSC` | `TRIG:LINK "LSC"` |  | yes |
| `Set_Trigger_Link_MAV` | `TRIG:LINK "MAV"` |  | yes |
| `Set_Trigger_Link_OFF` | `TRIG:LINK "OFF"` |  | yes |
| `Set_Trigger_Link_OPC` | `TRIG:LINK "OPC"` |  | yes |
| `Set_Trigger_Link_OPER` | `TRIG:LINK "OPER"` |  | yes |
| `Set_Trigger_Link_QUES` | `TRIG:LINK "QUES"` |  | yes |
| `Set_Trigger_Link_RQS` | `TRIG:LINK "RQS"` |  | yes |
| `Set_Trigger_Link_RTG` | `TRIG:LINK "RTG"` |  | yes |
| `Set_Trigger_Link_STC` | `TRIG:LINK "STC"` |  | yes |
| `Set_Trigger_Link_STS` | `TRIG:LINK "STS"` |  | yes |
| `Set_Trigger_Link_SUM3` | `TRIG:LINK "SUM3"` |  | yes |
| `Set_Trigger_Link_TDC` | `TRIG:LINK "TDC"` |  | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_HOLD` | `TRIG:SOUR HOLD` |  | yes |
| `Set_Trigger_Source_LINK` | `TRIG:SOUR LINK` |  | yes |
| `Set_Trigger_Source_TTLT` | `TRIG:SOUR TTLT` |  | yes |
| `Set_Trigger_Start_Link` | `TRIG:STAR:LINK "<value>"` | enum | yes |
| `Set_Trigger_Start_Link_CC` | `TRIG:STAR:LINK "CC"` |  | yes |
| `Set_Trigger_Start_Link_CV` | `TRIG:STAR:LINK "CV"` |  | yes |
| `Set_Trigger_Start_Link_ESB` | `TRIG:STAR:LINK "ESB"` |  | yes |
| `Set_Trigger_Start_Link_LSC` | `TRIG:STAR:LINK "LSC"` |  | yes |
| `Set_Trigger_Start_Link_MAV` | `TRIG:STAR:LINK "MAV"` |  | yes |
| `Set_Trigger_Start_Link_OFF` | `TRIG:STAR:LINK "OFF"` |  | yes |
| `Set_Trigger_Start_Link_OPC` | `TRIG:STAR:LINK "OPC"` |  | yes |
| `Set_Trigger_Start_Link_OPER` | `TRIG:STAR:LINK "OPER"` |  | yes |
| `Set_Trigger_Start_Link_QUES` | `TRIG:STAR:LINK "QUES"` |  | yes |
| `Set_Trigger_Start_Link_RQS` | `TRIG:STAR:LINK "RQS"` |  | yes |
| `Set_Trigger_Start_Link_RTG` | `TRIG:STAR:LINK "RTG"` |  | yes |
| `Set_Trigger_Start_Link_STC` | `TRIG:STAR:LINK "STC"` |  | yes |
| `Set_Trigger_Start_Link_STS` | `TRIG:STAR:LINK "STS"` |  | yes |
| `Set_Trigger_Start_Link_SUM3` | `TRIG:STAR:LINK "SUM3"` |  | yes |
| `Set_Trigger_Start_Link_TDC` | `TRIG:STAR:LINK "TDC"` |  | yes |
| `Set_Trigger_Start_Delay` | `TRIGger:STARt:DELay <value>` | numeric | yes |
| `Set_Trigger_Start_Source` | `TRIGger:STARt:SOURce <value>` | enum | yes |
| `Set_Trigger_Start_Source_BUS` | `TRIGger:STARt:SOURce BUS` |  | yes |
| `Set_Trigger_Start_Source_EXT` | `TRIGger:STARt:SOURce EXT` |  | yes |
| `Set_Trigger_Start_Source_HOLD` | `TRIGger:STARt:SOURce HOLD` |  | yes |
| `Set_Trigger_Start_Source_LINK` | `TRIGger:STARt:SOURce LINK` |  | yes |
| `Set_Trigger_Start_Source_TTLT` | `TRIGger:STARt:SOURce TTLT` |  | yes |
| `Set_Voltage` | `VOLT <value>` | numeric |  |
| `Set_Voltage_Alc_Source` | `VOLT:ALC:SOUR <value>` | enum | yes |
| `Set_Voltage_Sense_Source` | `VOLT:SENS:SOUR <value>` | enum | yes |
| `Set_Voltage_Trigger` | `VOLT:TRIG <value>` | numeric | yes |

### do (66)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Reset_Module` | `*RST` |  | yes |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Calibrate_Aut` | `CAL:AUT` |  | yes |
| `Do_Calibrate_Current` | `CAL:CURR` |  | yes |
| `Do_Calibrate_Current_Data` | `CAL:CURR:DATA` |  | yes |
| `Do_Calibrate_Current_Level` | `CAL:CURR:LEV` |  | yes |
| `Do_Calibrate_Passcode` | `CAL:PASS` |  | yes |
| `Do_Calibrate_Sav` | `CAL:SAV` |  | yes |
| `Do_Calibrate_Voltage` | `CAL:VOLT` |  | yes |
| `Do_Calibrate_Voltage_Data` | `CAL:VOLT:DATA` |  | yes |
| `Do_Calibrate_Voltage_Level` | `CAL:VOLT:LEV` |  | yes |
| `Do_Calibrate_Voltage_Protection` | `CAL:VOLT:PROT` |  | yes |
| `Do_Current_Data` | `CURR:DATA` |  | yes |
| `Do_Current_Immediate` | `CURR:IMM` |  | yes |
| `Do_Current_Level` | `CURR:LEV` |  | yes |
| `Do_Current_Level_Immediate` | `CURR:LEV:IMM` |  | yes |
| `Do_Current_Level_Trigger` | `CURR:LEV:TRIG` |  | yes |
| `Do_Current_List` | `CURR:LIST` |  | yes |
| `Do_Current_Mode` | `CURR:MODE` |  | yes |
| `Do_Current_Mode_List` | `CURR:MODE:LIST` |  | yes |
| `Do_Current_Protection` | `CURRent:PROTection` |  | yes |
| `Do_Display_Status` | `DISP:STAT` |  | yes |
| `Do_Immediate_Amplitude` | `:IMMediate:AMPLitude` |  | yes |
| `Do_Initiate_Immediate` | `INIT:IMM` |  | yes |
| `Select_Channel` | `INST:NSEL <chan>` |  | yes |
| `Do_List_Count` | `LIST:COUN` |  | yes |
| `Do_List_Current` | `LIST:CURR` |  | yes |
| `Do_List_Dwel` | `LIST:DWEL` |  | yes |
| `Do_List_Step` | `LIST:STEP` |  | yes |
| `Do_List_Voltage` | `LIST:VOLT` |  | yes |
| `Output_OFF` | `OUTP OFF` |  |  |
| `S1_OFF` | `OUTP OFF` |  | yes |
| `Output_ON` | `OUTP ON` |  |  |
| `S1_ON` | `OUTP ON` |  | yes |
| `Do_Output_Dfi` | `OUTP:DFI` |  | yes |
| `Do_Output_Protection` | `OUTP:PROT` |  | yes |
| `Clear_Protection` | `OUTP:PROT:CLE` |  | yes |
| `Do_Output_Ttltrg` | `OUTP:TTLT` |  | yes |
| `Do_Protection_Clear` | `OUTPut:PROTection:CLEar` |  | yes |
| `Do_Source_Voltage_Level_Immediate_Amplitude` | `SOUR:VOLT:LEV:IMM:AMPL` |  | yes |
| `Do_Source_Current_Level` | `SOURce:CURRent:LEVel` |  | yes |
| `Do_Source_Current_Level_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_Currlev_Trigger` | `SOURce:CURRent:LEVel:TRIGgered` |  | yes |
| `Do_Source_List` | `SOURce:LIST` |  | yes |
| `Do_Source_List_Current` | `SOURce:LIST:CURRent` |  | yes |
| `Do_Source_List_Voltage` | `SOURce:LIST:VOLTage` |  | yes |
| `Do_Source_Voltage_Level` | `SOURce:VOLTage:LEVel` |  | yes |
| `Do_Source_Voltage_Level_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltlev_Trigger` | `SOURce:VOLTage:LEVel:TRIGgered` |  | yes |
| `Do_Source_Voltage_Protection` | `SOURce:VOLTage:PROTection` |  | yes |
| `Do_Status_Pre` | `STAT:PRE` |  | yes |
| `Do_Trigger_Immediate` | `TRIG:IMM` |  | yes |
| `Do_Trigger_Start_Immediate` | `TRIGger:STARt:IMMediate` |  | yes |
| `Do_Ttltrg_Link` | `TTLT:LINK` |  | yes |
| `Do_Voltage_Immediate` | `VOLT:IMM` |  | yes |
| `Do_Voltage_Level` | `VOLT:LEV` |  | yes |
| `Do_Voltage_Level_Immediate` | `VOLT:LEV:IMM` |  | yes |
| `Do_Voltage_Level_Trigger` | `VOLT:LEV:TRIG` |  | yes |
| `Do_Voltage_List` | `VOLT:LIST` |  | yes |
| `Do_Voltage_Mode` | `VOLT:MODE` |  | yes |
| `Do_Voltage_Protection_Level` | `VOLT:PROT:LEV` |  | yes |
| `Do_Voltage_Tiug` | `VOLT:TIUG` |  | yes |

### rig (4)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_S1_Levels` | `VOLT <volt>;:CURR <curr>` | numeric | yes |
| `Set_Levels` | `VOLT <voltage>;:CURR <current>` | numeric |  |
| `Set_Voltage_Current` | `VOLT <voltage>;:CURR <current>` | integer | yes |
| `Set_Protection` | `VOLT:PROT <ovp_level>;:CURR:PROT:STAT <ocp_state>` | integer | yes |

### nab (74)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Opt` | `*OPT?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Calibrate_Status` | `CALibrate:STATe?` |  | yes |
| `Get_Current_Trigger` | `CURR:TRIG?` |  | yes |
| `Get_Display_Window_Status` | `DISPlay:WINDow:STAT?` |  | yes |
| `Get_Immediate_Amplitude` | `:IMMediate:AMPlitude?` |  | yes |
| `Get_Initiate_Continuous` | `INITiate:CONTinuous?` |  | yes |
| `Get_List_Current_Points` | `LIST:CURR:POIN?` |  | yes |
| `Get_List_Dwel_Points` | `LIST:DWEL:POIN?` |  | yes |
| `Get_List_Voltage_Points` | `LIST:VOLT:POIN?` |  | yes |
| `Get_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  |  |
| `Read_Values` | `MEAS:VOLT?;:MEAS:CURR?` |  | yes |
| `Get_Output_Relay_Status` | `OUTP:REL:STAT?` |  | yes |
| `Get_Output_Relay` | `OUTP:REL?` |  | yes |
| `Get_Output_Ttltrg_Link` | `OUTP:TTLT:LINK?` |  | yes |
| `Get_Output_Ttltrg_Source` | `OUTP:TTLT:SOUR?` |  | yes |
| `Get_Output_Ttltrg_Status` | `OUTP:TTLT:STAT?` |  | yes |
| `Get_Output_Dfi_Link` | `OUTPut:DFI:LINK?` |  | yes |
| `Get_Output_Dfi_Source` | `OUTPut:DFI:SOUR?` |  | yes |
| `Get_Output_Dfi_Status` | `OUTPut:DFI:STATe?` |  | yes |
| `Get_Output_Protection_Delay` | `OUTPut:PROTection:DELay?` |  | yes |
| `Get_Output_Relay_Polarity` | `OUTPut:RELay:POLarity?` |  | yes |
| `Get_Output_Status` | `OUTPut:STATe?` |  | yes |
| `Get_Questionable_Event` | `QUES:EVEN?` |  | yes |
| `Get_Source_Current_Level_Immediate_Amplitude` | `SOUR:CURR:LEV:IMM:AMPL?` |  | yes |
| `Get_Source_Current_Level_Trigger_Amplitude` | `SOUR:CURR:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_List_Dwel_Points` | `SOUR:LIST:DWEL:POIN?` |  | yes |
| `Get_Source_List_Dwel` | `SOUR:LIST:DWEL?` |  | yes |
| `Get_Source_List_Step` | `SOUR:LIST:STEP?` |  | yes |
| `Get_Source_Voltage_Level_Trigger_Amplitude` | `SOUR:VOLT:LEV:TRIG:AMPL?` |  | yes |
| `Get_Source_Voltage_Protection_Level` | `SOUR:VOLT:PROT:LEV?` |  | yes |
| `Get_Source_Voltage_Sense` | `SOUR:VOLT:SENS?` |  | yes |
| `Get_Source_Current_Mode` | `SOURce:CURRent:MODE?` |  | yes |
| `Get_Source_Current_Protection_Status` | `SOURce:CURRent:PROTection:STATe?` |  | yes |
| `Get_Source_List_Count` | `SOURce:LIST:COUNt?` |  | yes |
| `Get_Source_List_Current_Points` | `SOURce:LIST:CURRent:POINts?` |  | yes |
| `Get_Source_List_Dwfl_Points` | `SOURce:LIST:DWFL1:POINts?` |  | yes |
| `Get_Source_List_Voltage_Points` | `SOURce:LIST:VOLTage:POINts?` |  | yes |
| `Get_Source_Voltage_Mode` | `SOURce:VOLTage:MODE?` |  | yes |
| `Get_Source_Voltage_Sense_Source` | `SOURce:VOLTage:SENSe:SOURce?` |  | yes |
| `Get_Souri_Voltage_Level_Immediate_Amplitude` | `SOURI:VOLT:LEV:IMM:AMPL?` |  | yes |
| `Get_Status_Operation_Condition` | `STAT:OPER:COND?` |  | yes |
| `Get_Status_Operation_Enable` | `STAT:OPER:ENAB?` |  | yes |
| `Get_Status_Operation_Event` | `STAT:OPER:EVEN?` |  | yes |
| `Get_Status_Operation_Ntransition` | `STAT:OPER:NTR?` |  | yes |
| `Get_Status_Operation_Ptransition` | `STAT:OPER:PTR?` |  | yes |
| `Get_Status_Operation` | `STAT:OPER?` |  | yes |
| `Questionable_Condition` | `STAT:QUES:COND?` |  |  |
| `Get_Status_Questionable_Enable` | `STAT:QUES:ENAB?` |  | yes |
| `Get_Status_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_Status_Questionable` | `STAT:QUES?` |  | yes |
| `Get_Status_Questionable_Ntransition` | `STATus:QUEStionable:NTRansition?` |  | yes |
| `Get_Status_Questionable_Ptransition` | `STATus:QUEStionable:PTRansitiion?` |  | yes |
| `Read_Error` | `SYST:ERR?` |  |  |
| `Get_System_Version` | `SYST:VERS?` |  | yes |
| `Get_Trigger_Delay` | `TRIG:DEL?` |  | yes |
| `Get_Trigger_Link` | `TRIG:LINK?` |  | yes |
| `Get_Trigger_Source` | `TRIG:SOUR?` |  | yes |
| `Get_Trigger_Start_Delay` | `TRIGger:STARt:DELay?` |  | yes |
| `Get_Trigger_Start_Link` | `TRIGger:STARt:LINK?` |  | yes |
| `Get_Trigger_Start_Source` | `TRIGger:STARt:SOURce?` |  | yes |
| `Get_Voltage_Alc_Source` | `VOLT:ALC:SOUR?` |  | yes |
| `Get_Voltage_Protection` | `VOLT:PROT?` |  | yes |
| `Get_Voltage_Sense_Source` | `VOLT:SENS:SOUR?` |  | yes |
| `Get_Voltage_Sense` | `VOLT:SENS?` |  | yes |
| `Get_Voltage_Trigger` | `VOLT:TRIG?` |  | yes |
| `module_settings` | `VOLT?;:CURR?;:OUTP?;:MEAS:VOLT?;:MEAS:CURR?;:STAT:OPER:COND?` |  |  |
