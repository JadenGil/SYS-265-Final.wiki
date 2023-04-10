



nwdiag {

  
  FWteam6;


  network domains {
  FWteam6;
  hubert.local;
  hubert2.local;
  
  }

  
   group {
        color = "#FFAAAA";
        
        workstation1;
        hubert.local;
        
    }
  
   group {
        color = "ADD8E6"
        workstation2;
        hubert2.local;
    }
  network LAN {
     
      address = "172.16.1.x"
      workstation1 [address = "172.16.1.102"];
      workstation2 [address = "172.16.1.103"];
    
  }
}
@enduml