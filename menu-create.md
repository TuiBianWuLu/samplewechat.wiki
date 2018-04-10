> menuButtons := menu.CreateMenuButton{

    Buttons: []menu.Button{

        {Name: "今晚", Type: "view", Url: "https://www.baidu.com"},

        {Name: "今晚吃屎", Type: "click", SubButton: []menu.Button{

            {Name: "今晚吃鸡吧", Type: "view", Url: "https://www.igetget.com/"},
        }},
        
        }, MatchRule: menu.MatchRule{Sex:"1"}}

        res, err := wechat.Menu().CreateMenu(menuButtons)