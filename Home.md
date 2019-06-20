Welcome to the Swift-UserDefaults wiki!

struct User : Codable {
    
    let name : String = ""
    let id : Int = 10
}

        Defaults.isLogin.save(true)
        
        guard let islogin : Bool  = Defaults.isLogin.get()  else {
            print("ee")
            return
        }
        print(islogin)
        
        Defaults.id.save(12)
        Defaults.lang.save("en")
        Defaults.user.save(User())
        guard let value : User  = Defaults.user.get()  else {
            print("ee")
            return
        }
        print(value)