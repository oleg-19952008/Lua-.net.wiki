**Welcome to the Lua-.net wiki!**
**Api metods :**
        string GetFreeMemory()   return string data of FreeMemory
  
  void Memory()  Run new thread for monitoring usable RAM
		  
  string FileReadToString(object adr) return data from file in type data string

  string[] FileReadToStringArray(object adr) return data from file in type data string[]

  byte[] FileReadByte(string adr) return data from file in type data byte
   
  string DecodeFileFromBase64(object s) return decoding file from Base64, type data string
        
  string EncodeFileToBase64(object s) return encoding file to Base64, type data string   
      
  void exec(object a) this method send signal for execute script

  void run(string a) this start app 
  
  void run_arg(string a, string arg) this start app and send arguments to app
    
  void echo(object a) = print()

  void MessageBox(string a) this show MessageBox, in Box text
     
  void pause_() pause     
 
  void Excteption(string s) this print info of Excteption for debug
       
  void import(string a) import selected script

  void ping(string ip) ping to selected ip address in IP V4
       
  int ToInt(object s)  Convert from type object to int
      
  string EncodeBase64(object a) Encoding text to text in encoding base64
  
  string DecodeBase64(object a) decoding text from text in encoding base64
      