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
#LineEdit
    var text string
    LineEdit{ Text: text, }
#TextEdit
    var text string
    TextEdit{
    ColumnSpan: 2,
    MinSize:    Size{100, 50},
    Text:       text,
    },
#Composite 组合类似panel的功能
    Composite{
    Layout: Grid{Columns: 2},
    Children: []Widget{
    Label{ Text: "Name:", },
    },
    }