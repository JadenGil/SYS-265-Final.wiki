
nwdiag {
  network domains {
  hubert.local;
  hubert2.local;
  
  }
  network domain {
      address = "45.x.x.x/24"

      FWteam6[address = "45.x.x.1"];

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
      FWteam6
      address = "172.16.1.x"
      workstation1 [address = "172.16.1.102"];
      workstation2 [address = "172.16.1.103"];
    
  }
}
@enduml