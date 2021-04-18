## 什么是 Wireguard
Wireguard 是一个三层 VPN。它很轻，而且很快！并且已经集成在 Linux 内核中。我们推荐使用 Wireguard 来连接各个节点。

首先，您需要生成公钥和私钥。
`$ wg genkey | tee privatekey | wg pubkey > publickey`

## 配置 Wireguard 隧道

首先，您需要创建 Wireguard 配置文件：
````
# ayakauniverse_example.conf
[Interface]
PrivateKey = <private_key>                  # 上一步生成的 PrivateKey 填这里
ListenPort = <YOUR_LOCAL_UDP_PORT>          # 随意，建议与对端的小伙伴沟通
Table = off                                 # 关闭自动添加路由表，防止一瞬断网 ( 
Address = <Link-local>                      # 隧道内的 IP 地址，建议使用 IPv6 Link-local. 在 fe80::/64 段中任意选择，多台服务器可以重复（不会出大问题）。
MTU = 1420                                  # 根据网络环境可适当调大或调小，一般 PPPoE 的家庭网络环境建议使用 1420


[Peer]
PublicKey = <public_key_of_your_peer>       # 对方的 PublicKey
AllowedIPs = ::/0                           # 也可以填入 Ayaka Universe IP 段
Endpoint = <end_point_hostname_or_ip:port>  
PersistentKeepalive = 25                    # (可选) 国内网络环境也许会遇到各种奇奇怪怪的问题，国内机器建议加入。

````
保存，然后执行：         
`wg-quick up ayakauniverse_example`         

如果需要开机启动，可以执行：        
`systemctl enable wg-quick@ayakauniverse_example`        

执行 `ping6 <Peer Link-local>%<Device for the wg tunnel>` ，如果能收到回复，则说明 Wireguard 隧道配置成功！

## 配置 Bird2

请注意， Ayaka Universe 是 **纯 IPv6** 网络。        
Bird 2 的默认配置位于 `/etc/bird.conf`，这个路径可能会因为您使用的发行版的不同而改变。        

### Bird2 示例配置文件

* `/etc/bird.conf`:

````
################################################
#               Variable header                #
################################################

define IANA_IP = <IANA_IP>
define OWNAS =  <OWNAS>;
define OWNIPv6 = <OWNIPv6>;
define OWNNETv6 = <OWNNETv6>;
define OWNNETSETv6 = [<OWNNETv6>+];

################################################
#                 Header end                   #
################################################

router id IANA_IP;

protocol device {
    scan time 10;
}

/*
 *  Utility functions
 */

function is_self_net_v6() {
  return net ~ OWNNETSETv6;
}

# NOT YET IMPLEMENTED
# roa6 table ayakauniverse_roa_v6;

# protocol static {
#     roa6 { table ayakauniverse_roa_v6; };
#     include "/etc/bird/roa_ayakauniverse_v6.conf";
# };

function is_valid_network_v6() {
  return net ~ [
    ae10::/16{32,64} # ULA address space as per RFC 4193
  ];
}

protocol kernel {
    scan time 20;
    
    ipv6 {
        import none;
        export filter {
            if source = RTS_STATIC then reject;
            krt_prefsrc = OWNIPv6;
            accept;
        };
    };
};

protocol static {
    route OWNNETv6 reject;

    ipv6 {
        import all;
        export none;
    };
}

template bgp aupeers {   # Name for the template is aupeers
    local as OWNAS;
    path metric 1;
   
    ipv6 {
        import filter {
          if is_valid_network_v6() && !is_self_net_v6() then {
            # ROA NOT YET IMPLEMETNED
            ########################
            # if (roa_check(ayakauniverse_roa_v6, net, bgp_path.last) != ROA_VALID) then {
            #   print "[ayakauniverse] ROA check failed for ", net, " ASN ", bgp_path.last;
            #   reject;
            # } else 
            accept;
          } else reject;
        };
        export filter { if is_valid_network_v6() && source ~ [RTS_STATIC, RTS_BGP] then accept; else reject; };
        import limit 1000 action block; 
    };
}


include "/etc/bird/peers/*";
````

* `/etc/bird/peers/peer_name.conf`:          

````
protocol bgp au_[PEER_NAME]_v6 from aupeers {
    neighbor [YOUR_LINK_LOCAL_IP] % 'au-[PEER_NAME]' as [YOUR_ASN];
    direct;
    # 在 IPv6 BGP 中禁用 IPv4 路由传递
    ipv4 {
        import none;
        export none;
    };
};
````




