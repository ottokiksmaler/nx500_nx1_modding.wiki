this shows how eUI_VALUE_ITEM are grouped:

    
    eUI_VALUE_ITEM <= 0x308 => UI_Get_Value_Capture_Menu(eUI_VALUE_ITEM)
    eUI_VALUE_ITEM <= 0x4a2 => UI_Get_Value_PB_Menu(eUI_VALUE_ITEM) ( what is PB ???)
    eUI_VALUE_ITEM <= 0x063 => UI_Get_Value_Common_Menu(eUI_VALUE_ITEM)
    eUI_VALUE_ITEM <= 0x83b => UI_Get_Value_Control(eUI_VALUE_ITEM)
    eUI_VALUE_ITEM <= 0xa00 => UI_Get_Value_Development_Menu(eUI_VALUE_ITEM)
    eUI_VALUE_ITEM <= 0xc68 => UI_Get_Value_WiFi_Info(eUI_VALUE_ITEM)

anything else returns 0