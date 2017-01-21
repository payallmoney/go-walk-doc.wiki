 go-walk-doc is about https://github.com/lxn/walk 

#Label
`Label{ Text: "插件目录", }`
#Combo

    var plugindirs = []string{"测试", "车时 "}
    var selected string
    ComboBox{
    Value: &selected,
    Model: plugindirs,
    }
#CheckBox
    var data = false
    CheckBox{
    Checked: data,
    Text:    "测试",
    }