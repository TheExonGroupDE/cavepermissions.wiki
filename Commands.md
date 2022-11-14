# Befehle für alle
`Es gibt keine Befehle für alle > Vorbereitung auf die V1.1`

***

# Befehle für Teamler

`/cp`                                                                                                                                                             
Öffne hiermit die Befehlsliste im Spiel                                                                                                                            
(Du kannst über die Befehle mit deiner Maus gehen, und eine nähere Beschreibung dessen erhalten)                                                                

`/cp listgroup`                                                                                                                                                 
Hier kannst du alle Gruppen auf dem Server nachlesen                                                                                                            

`/cp setdflgroup [Gruppennamen]`                                                                                                                                   
Ändere die Standard Gruppe die du über den `/cp listgroup` Befehl markiert siehst.                                                                             
* Alle Spieler aus der Standard Gruppe werden der neuen Standard Gruppe zugeteilt                                                                             

`/cp setgroup [Spielername] [Gruppenname]`                                                                                                                       
Setze einem Spieler eine Gruppe                                                                                                                               

`/cp delgroup [Spielername]`                                                                                                                                  
Entferne die Gruppe eines Spielers                                                                                                                           
> Er wird somit wieder in die Default Gruppe gesteckt                                                                                                                

`/cp agroup [Gruppenname] [Gruppen-Priorität]`                                                                                                                 
Hier kannst du neue Gruppen erstellen
> Erklärung Gruppen-Priorität: Diese Priorität hängt mit der Tablist zusammen und setzt die Spieler, je nach höhe dieser Prio höher oder tiefer                
>                              Wenn die User Gruppe **1000** Priorität hat und die Admin Gruppe **1** wird diese über den User stehen                           

`/cp agroupperm [Gruppenname] [Permission]`                                                                                                                  
Du kannst der angegeben Gruppe Permissions zu weisen                                                                                                          

`/cp aworldperm [Gruppenname] [Permission]`                                                                                                                           
Hier kannst du eine Welt-Permissions setzen, diese ist nur für eine bestimmte Welt aktiv                                                                            

`/cp aplayerperm [Gruppenname] [Permission]`                                                                                                                        
Füge einen Spieler eine neue Permission hinzu                                                                                                                   
> Der Spieler muss hierfür Online sein                                                                                                                          

`/cp aplayerworldperm [Spielername] [Permission]`                                                                                                                 
Der Spieler erhält in einer bestimmten Welt, eine Permission.                                                                                                        
> Der Spieler muss hierfür Online sein                                                                                                                              
> Die Welt wird von dem Teamler genommen das heißt du musst in der Welt sein, wo du die Permission vergeben willst                                                   

`/cp rgroup [Gruppenname]`                                                                                                                                      
Entferne eine Gruppe                                                                                                                                                
> Du kannst nicht die Default Gruppe entfernen                                                                                                                           

`/cp rgroupperm [Gruppenname] [Permission]`                                                                                                                    
Entferne eine Permission von einer Gruppe                                                                                                                             

`/cp rworldperm [Gruppenname] [Permission]`                                                                                                                            
Entferne eine Permission von einer Welt                                                                                                                       

`/cp rplayerperm [Spielername] [Permission]`                                                                                                                   
Entferne eine Spieler Permission                                                                                                                                                     

`/cp rplayerworldperm [Spielername] [Permission]`                                                                                                                    
Entferne eine Permission von einem Spieler aus einer Welt                                                                                                             