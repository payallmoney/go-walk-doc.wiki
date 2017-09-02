 go-walk-doc is about https://github.com/lxn/walk 

#Label 文本框

`Label{ Text: "插件目录", }`

#Combo 下拉框

    var plugindirs = []string{"测试", "车时 "}
    var selected string
    ComboBox{
    Value: &selected,
    Model: plugindirs,
    }
#CheckBox 多选框

    var data = false
    CheckBox{
    Checked: data,
    Text:    "测试",
    }
#LineEdit 文本框

    var text string
    LineEdit{ Text: text, }

#TextEdit 多行文本框

    var text string
    TextEdit{
    ColumnSpan: 2,
    MinSize:    Size{100, 50},
    MaxSize: Size{100, 50},
    Text:       text,
    },

#Composite 组合类似panel的功能

    Composite{
    Layout: Grid{Columns: 2},
    Children: []Widget{
    Label{ Text: "Name:", },
    },
    }

#HSpacer 行填空

    HSpacer{}

#VSpacer 列填空

    VSpacer{}

