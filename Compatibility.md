# Compatibility 

The games and programs listed here have been tested with RetroSpy.

### **Services**
| Service | Full Name | Status | Notes |
| ------- | :-------: | :----: | :---: |
| PlayerSearch | GameSpy Presence: Search Manager Server | Working (85%) | Missing "searchusers", "others", "profilelist",  "productmaching", "checknicks", and several functions with UniqueNickname handling (like NewUser) | 
| PlayerSpy | GameSpy Presence: Connection Manager Server | Working (90%) | Missing a thread to drop player connection after a timeout, also missing some comments (like newuser) and profile picture upload. Profile info flags should not work correctly |
| QueryReport2 | GameSpy Query Reporting 2 Server | Working (2%) | Only have an hard-coded avaiability check |
| PeerChar | GameSpy IRC Chatting Server | Not working | |
| NatNeg | GameSpy NAT Negotiation Server | Working (?%) | Missing a real handling of the two remaning IPs (natneg2 and natneg3) |
| NAS/NASWII | Nintendo Wifi Connection Authentication Server | Not Working | Missing backend conection to GameSpy Server |
| EA FESL | Electronic Arts FESL Server | Not Working | |


### **Windows**
| Game | Status | Notes|
| ------- | :----: | ----- |
| GameSpy Arcade | Working | |
| GameSpy 3D | Not Working | RetroSpy emulator doesn't support Master server or Serverbrowsing used in this title |
| Crysis 2 | Not Working | Stuck after the login (It requires PeerChat Server) |
| Worms 3D | Not Working | Creates account correctly, but the nickname checking isn't supported on GPSP |
| Worms Forts: Under Siege | Not Working | Nickname checking isn't supported on GPSP |
| Need for Speed: Carbon | Not Working | Requires EA FESL server |
| Command & Conquer: Red Alert 3 | Not Working | Requires EA FESL server |
| Imperium III: Great battles of Rome | Not Working | RetroSpy emulator doesn't support Master server |

### **Mac OS**  
| Game | Status | Notes|
| ------- | :----: | ----- |

### **PS2**  
| Game | Status | Notes |
| ------- | :----: | ----- |
 
### **PS3**  
| Game | Status | Notes |
| ------- | :----: | ----- |

### **Xbox**  
| Game | Status | Notes |
| ------- | :----: | ----- |

### **Xbox 360**  
| Game | Status | Notes |
| ------- | :----: | ----- |

### **Wii**  
| Game | Status | Notes |
| ------- | :----: | ----- |

### **DS**  
| Game | Status | Notes |
| ------- | :----: | ----- |
| Pokémon Black | Not working | With a fake/hardcoded NAS server, it's able to login correctly to GPCM |

