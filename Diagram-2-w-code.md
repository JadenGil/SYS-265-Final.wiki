![diagram2](https://user-images.githubusercontent.com/89803454/232542369-6f9f8c92-99e4-47c5-93ef-d14fed35c083.png)
@startuml

skin rose

nwdiag {
      network domains {
      hubert.local;
      hubert2.local
      
      

  }
     network {
     mgmt2;
     util;
     description = "util joined to hubert domain";
     hubert.local
     hubert2.local
    }
    group {
    color = "93E9BE";
    hubert.local;
    hubert2.local;
    util;
    mgmt2;
  } 
  network dhcps {
      mgmt2
      dhcp1 [address = "172.16.1.10"];
      dhcp2 [address = "172.16.1.11"];
      
  }
  group {
      color = "EDA999";  
      description = "dhcps assign IPs for the systems";
      dhcp1;
      wks1;
      dhcp2;
      wks2;
  }    
  network systems {
      dhcp1;
      dhcp2;
      wks1 [address = "172.16.1.100"];
      description = "addresses assigned by dhcp services";
      wks2 [address = "172.16.1.150"];
}
@enduml