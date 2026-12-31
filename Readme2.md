# CCNP2
-----------------------------------------------------------------
network switching and forwarding - packet forwading
----------------------------------------------------------------
- L1 ~ L2

- enhanced TCP/IP model
  - OSI 계층과 L1 - L4 까지 동일하게 매핑
  - OSI 계층의 L5 - L7 부터, TCP/IP model은 L5로 매핑한다.

<img width="1910" height="937" alt="image" src="https://github.com/user-attachments/assets/1fb96bfd-d698-4c7b-9a1f-96766ee2437a" />

- Dot1q tag (4 byte)
  - TPID, 0x8100 (2byte)
  - TCI (2byte)
    - PCP(Cos), priority code point, 3bit. 000 to 111
    - DEI(CFI), drop eligible indicator, 혼잡시 드랍 여부 flag, 1bit
    - vlan id, 12bit-

<img width="1865" height="910" alt="image" src="https://github.com/user-attachments/assets/239b8243-6b2b-4b70-ba3f-8bf633659119" />

- MAC address table은 논리적, control plane 영역이고,
- MAC table 기반으로 제작된 CAM은 물리적인 data plane 영역이고, 사실상 MAC과 CAM은 같은 개념임
- show interface [ ] switchport , show interface status
- mac address static은 특정 mac 주소로 향하는 트래픽을 특정 포트로 보내는 기술, 특정 mac을 특정 포트로 고정하는건 port security
<img width="878" height="454" alt="image" src="https://github.com/user-attachments/assets/0f425e56-635b-48d2-b3b0-4c08fcf6c323" />

------------------------------------------------------------------
- packet forwarding architecture

<img width="1780" height="767" alt="image" src="https://github.com/user-attachments/assets/558fc377-c11b-4fbd-b4cb-1b852ce633f3" />

- flow : source , destination IP 및 port 와 프로토콜이 같은 모든 패킷

<img width="1911" height="842" alt="image" src="https://github.com/user-attachments/assets/cff15805-6a86-4fa7-9b8f-5135a6d410d7" />

<img width="1904" height="826" alt="image" src="https://github.com/user-attachments/assets/6f1c41bd-b6a4-4390-915a-abe7cb1c2774" />

<img width="1901" height="824" alt="image" src="https://github.com/user-attachments/assets/19d7dffa-7eb8-4436-a9b9-1495c49a91ef" />
- ASIC은 유연성이 없는 고정 역할, NPU는 재프로그래밍이 가능함

<img width="1904" height="823" alt="image" src="https://github.com/user-attachments/assets/295c9ed3-6554-4ffb-9f91-46786e568b02" />

<img width="1907" height="821" alt="image" src="https://github.com/user-attachments/assets/86a21f4d-e57c-4d35-931f-3baad048ddb4" />

--------------------------------------------------------------------
# STP - 802.1D
--------------------------------------------------------------------
- PVST , PVST+ 는 cisco 독자 프로토콜
- 802.1W (RSTP), 802.1S (MSTP)는 표준

<img width="1901" height="917" alt="image" src="https://github.com/user-attachments/assets/95866a3e-3a0e-47fb-97ba-00bd66b74aca" />
<img width="1901" height="915" alt="image" src="https://github.com/user-attachments/assets/35a6f814-1a26-4b22-aeae-57a0c5d4e46a" />

--------------------------------------------------------------------
# PVST+
--------------------------------------------------------------------
<img width="1878" height="891" alt="image" src="https://github.com/user-attachments/assets/40c7f242-3cda-43d7-962a-623ef613866f" />

<img width="1883" height="902" alt="image" src="https://github.com/user-attachments/assets/c7009823-682f-4faa-a283-6ba2891d0042" />

<img width="1874" height="889" alt="image" src="https://github.com/user-attachments/assets/6103a151-7d96-49d5-b5b8-e6facd9afb72" />

<img width="1847" height="878" alt="image" src="https://github.com/user-attachments/assets/2af823a2-082b-42a3-babd-c56b190ff500" />

<img width="1859" height="864" alt="image" src="https://github.com/user-attachments/assets/4d987805-5dbb-40ad-9951-4243b7f09831" />

<img width="1832" height="886" alt="image" src="https://github.com/user-attachments/assets/4f85496f-fa64-4653-98fc-0d83bb673004" />

<img width="1854" height="874" alt="image" src="https://github.com/user-attachments/assets/0ddf175f-6015-4ba3-adfc-d9056f88815e" />

-----------------------------------------------------------------------
# STP convergence
-----------------------------------------------------------------------
<img width="1889" height="935" alt="image" src="https://github.com/user-attachments/assets/474bba7a-686a-4b11-8d75-ca0da1a3408e" />

<img width="1887" height="907" alt="image" src="https://github.com/user-attachments/assets/a00e427f-0745-4355-a5e6-5e6101bb790d" />

<img width="1888" height="938" alt="image" src="https://github.com/user-attachments/assets/b2a991da-b190-490c-9de8-353c7c74dacc" />

<img width="1885" height="937" alt="image" src="https://github.com/user-attachments/assets/6d8c0320-7fd3-4a32-8e40-ff078066727f" />

<img width="1889" height="938" alt="image" src="https://github.com/user-attachments/assets/98d1811a-3bae-4a87-ba5e-64b234dbb18e" />

-----------------------------------------------------------------------
# STP Tuning
-----------------------------------------------------------------------
<img width="1853" height="875" alt="image" src="https://github.com/user-attachments/assets/6765de67-b481-4065-b4f8-50ef9e72fde0" />

<img width="1908" height="950" alt="image" src="https://github.com/user-attachments/assets/660d4dbe-fe37-477f-b195-c00681b6873c" />

-----------------------------------------------------------------------
# STP protect and loop prevent
-----------------------------------------------------------------------
<img width="1886" height="881" alt="image" src="https://github.com/user-attachments/assets/eb430e3f-24ca-41f6-9462-339d2219ef1c" />

<img width="1906" height="935" alt="image" src="https://github.com/user-attachments/assets/b22c3f68-e27b-4891-b720-f0fe58f1aa02" />

 - UDLD 는 보통 fiber link(광)에 사용
 - Normal : 단방향 발견시 에러만 띄움
 - Aggressive : 단방향 발견시 err-disable
 - UDLD 기본 hello time (udp) 는 15초

<img width="1898" height="947" alt="image" src="https://github.com/user-attachments/assets/3843bddb-c69d-428a-b725-56bd06c81601" />


------------------------------------------------------------------------
#  RSTP 
------------------------------------------------------------------------
<img width="1888" height="941" alt="image" src="https://github.com/user-attachments/assets/30ea1736-df78-4970-bbfa-586a4a202ce5" />

<img width="1858" height="902" alt="image" src="https://github.com/user-attachments/assets/95c99d2e-bbac-440a-b0be-85853b32ec95" />

------------------------------------------------------------------------
# MSTP
------------------------------------------------------------------------
<img width="1910" height="927" alt="image" src="https://github.com/user-attachments/assets/f09fb5cc-b447-4bbe-8e84-4e4f4d10543c" />

<img width="1558" height="892" alt="image" src="https://github.com/user-attachments/assets/4696b9af-d5bd-4701-a41d-3093ec69f099" />

<img width="1904" height="929" alt="image" src="https://github.com/user-attachments/assets/324b2254-d422-4b35-9c26-4d9886daf414" />

<img width="1910" height="929" alt="image" src="https://github.com/user-attachments/assets/bb1beb23-31af-4d3a-912f-32251bfa3830" />

<img width="1901" height="928" alt="image" src="https://github.com/user-attachments/assets/3d1ad355-7d8d-4897-96c1-1d164f7265b6" />

<img width="1889" height="908" alt="image" src="https://github.com/user-attachments/assets/5461c54e-8b7a-429b-8dc7-f424883f20cf" />

<img width="1249" height="143" alt="image" src="https://github.com/user-attachments/assets/6b2c4ab8-6c4d-4dcb-a469-c20a0681487b" />

------------------------------------------------------------------------
# DTP
------------------------------------------------------------------------
<img width="1895" height="914" alt="image" src="https://github.com/user-attachments/assets/a7cf19eb-ccd2-4269-988f-df2233297cd1" />

<img width="1896" height="912" alt="image" src="https://github.com/user-attachments/assets/b2cdeda5-a990-4fa3-8a6b-374726dd4bac" />

<img width="1894" height="911" alt="image" src="https://github.com/user-attachments/assets/50fbf7d1-7496-42c5-8153-5f13f52366ef" />

<img width="1898" height="915" alt="image" src="https://github.com/user-attachments/assets/24e5a0ee-d87b-4408-acad-47648b11d216" />

<img width="1900" height="914" alt="image" src="https://github.com/user-attachments/assets/c06a8470-088f-4e65-89f0-64cc59e509b0" />

<img width="1898" height="914" alt="image" src="https://github.com/user-attachments/assets/f05e9729-ce2e-488c-aa74-170c21383f29" />

------------------------------------------------------------------------
# VTP
------------------------------------------------------------------------
<img width="1901" height="926" alt="image" src="https://github.com/user-attachments/assets/bc586c92-f323-4847-b23f-4af72975214c" />

<img width="1908" height="933" alt="image" src="https://github.com/user-attachments/assets/560bc076-ad75-485a-ab72-789b2798b405" />



------------------------------------------------------------------------
# Etherchannel
------------------------------------------------------------------------
<img width="1886" height="941" alt="image" src="https://github.com/user-attachments/assets/dcfd9b1b-5003-4ca8-9713-39afdc4a3ce8" />

<img width="1885" height="911" alt="image" src="https://github.com/user-attachments/assets/962ddb9c-b4cd-4465-aaff-9672a75065c8" />

<img width="1886" height="913" alt="image" src="https://github.com/user-attachments/assets/dfe3f98c-e7b3-44f7-81ad-d8410124a4db" />

<img width="1888" height="938" alt="image" src="https://github.com/user-attachments/assets/5be2cd12-5ea7-43a6-829a-9f007f816015" />

<img width="1889" height="940" alt="image" src="https://github.com/user-attachments/assets/6765d429-f977-41a9-ae38-bf0ae38ac1aa" />

<img width="1886" height="942" alt="image" src="https://github.com/user-attachments/assets/d1c01266-eba9-44c9-ada6-955338634c3f" />

<img width="640" height="792" alt="image" src="https://github.com/user-attachments/assets/d9400ca9-3605-459e-8b17-579ab3a72fc8" />

<img width="1909" height="932" alt="image" src="https://github.com/user-attachments/assets/7c16637c-c73b-4905-84e0-3a487c1942d8" />

<img width="1910" height="932" alt="image" src="https://github.com/user-attachments/assets/1985d3ed-7551-43e5-8f9b-a1818e27720b" />

<img width="1906" height="932" alt="image" src="https://github.com/user-attachments/assets/faab51f0-be0d-4cf9-975d-63e210dc40f7" />

<img width="1907" height="940" alt="image" src="https://github.com/user-attachments/assets/d338139b-cab6-4f29-b88b-74a3e24ff3ce" />

<img width="1912" height="937" alt="image" src="https://github.com/user-attachments/assets/ef44b3f6-b72f-4c51-b70d-ffc4a694b7da" />

<img width="562" height="773" alt="image" src="https://github.com/user-attachments/assets/6be9ae11-704d-42d0-8f10-1e7620b94aed" />

------------------------------------------------------------------------
# IP Routing Essential
------------------------------------------------------------------------
<img width="1912" height="937" alt="image" src="https://github.com/user-attachments/assets/8908cc75-3745-4417-be46-d88c77bf91cc" />

<img width="1919" height="866" alt="image" src="https://github.com/user-attachments/assets/3fc62ed5-6ba8-4c54-9b0c-e488d3b138e0" />

<img width="1919" height="880" alt="image" src="https://github.com/user-attachments/assets/4c160154-44bc-4f8d-a81e-045bdcaebe87" />

<img width="1888" height="933" alt="image" src="https://github.com/user-attachments/assets/8468f285-ca7c-4375-b40f-e17f05603ded" />

<img width="1901" height="954" alt="image" src="https://github.com/user-attachments/assets/908d55bf-0dfd-4f00-b7c7-19e816d38009" />

<img width="1916" height="955" alt="image" src="https://github.com/user-attachments/assets/0755c819-a9e0-47c3-a6d1-42c7129f90f0" />

<img width="1916" height="953" alt="image" src="https://github.com/user-attachments/assets/1d40ea85-db6c-4888-86c6-080d48a4ee9e" />

<img width="1904" height="948" alt="image" src="https://github.com/user-attachments/assets/ba5fea3a-7039-46be-b49f-8134f0103cb7" />

<img width="1873" height="923" alt="image" src="https://github.com/user-attachments/assets/a2e42b42-41b9-4c81-90b0-b9112eb099ef" />

<img width="1874" height="926" alt="image" src="https://github.com/user-attachments/assets/9315422a-95b4-4b97-bf03-495f0282eb59" />

<img width="1873" height="925" alt="image" src="https://github.com/user-attachments/assets/13cb46fc-6d50-4ed5-8c25-55d71fbd480f" />

<img width="1806" height="919" alt="image" src="https://github.com/user-attachments/assets/f6dec2d7-c07d-4fb7-80c4-14f9279e4a32" />

<img width="1840" height="932" alt="image" src="https://github.com/user-attachments/assets/b83b1077-7dfd-4a00-8871-4dd98356aa36" />

<img width="1789" height="794" alt="image" src="https://github.com/user-attachments/assets/07862a82-dee6-432a-85e0-0f5207fb3e9f" />

<img width="1809" height="845" alt="image" src="https://github.com/user-attachments/assets/ea8b16ca-0d1b-4f06-b932-27fcd588f854" />

<img width="1789" height="802" alt="image" src="https://github.com/user-attachments/assets/db8bd6f3-791a-43be-9e29-7e86b698f3b5" />

<img width="1805" height="800" alt="image" src="https://github.com/user-attachments/assets/0489b853-f0c6-4bda-9aae-a7684a27438a" />

<img width="1804" height="839" alt="image" src="https://github.com/user-attachments/assets/b4098e0e-e04f-4905-9021-5a3c3b605f90" />


------------------------------------------------------------------------
# EIGRP
------------------------------------------------------------------------
<img width="1877" height="923" alt="image" src="https://github.com/user-attachments/assets/95daa790-9b7e-4ea9-a09d-d1b540486836" />

<img width="1868" height="920" alt="image" src="https://github.com/user-attachments/assets/6bac1b21-07f7-4c5b-aa78-7ca4ac9dedbc" />

<img width="1868" height="889" alt="image" src="https://github.com/user-attachments/assets/4a5b3aac-a7c6-4b53-9a2a-f07e33abe590" />

<img width="1868" height="864" alt="image" src="https://github.com/user-attachments/assets/c794337d-fa29-4849-abe5-8800d0facf20" />

<img width="1865" height="961" alt="image" src="https://github.com/user-attachments/assets/8e619e39-27aa-44b6-a748-dbe432e78d01" />

<img width="1882" height="919" alt="image" src="https://github.com/user-attachments/assets/790b803a-7346-46b4-9b3a-21bc725d0932" />

<img width="1919" height="942" alt="image" src="https://github.com/user-attachments/assets/fbcab947-06af-4515-b80c-824f6347628d" />

<img width="1919" height="944" alt="image" src="https://github.com/user-attachments/assets/9685c3e9-fdcb-47b3-970b-752abccc91c2" />


------------------------------------------------------------------------------
# OSPF
------------------------------------------------------------------------------
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/076772c1-4200-4aa7-b897-8c1bbb068920" />

- 각 라우터는 LSU를 보내어 서로 LSA(네트워크 토폴로지) 를 주고 받는다, 그리고 그 정보는 각자의 LSDB 에 저장된다.
- OSPF는 3개의 테이블을 가진다.
  - Neighborship table
  - LSDB
  - Routing table

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6aeb14c0-3be4-4c96-9770-e060bff8ee9d" />

- 기본적으로 서로 다른 영역끼리는 LSA를 전파하지 않음

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/82c2c5de-6dd9-4525-b568-c5f10dff1aae" />

- 하지만 백본을 통해서 LSA type 3을 주고받아, 다른 영역의 네트워크로 통하는 간략한 정보를 취득함
- 같은 영역에 있는 Router들은 같은 LSDB를 가진다.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/427a1ced-ec91-4288-bc87-567bd87891ed" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bb24d8a0-af11-470c-81b0-6da13e6f0077" />


- OSPF를 구성하는 두 가지 방법
  - network 문
  - interface 문


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab07c6cd-34da-4926-832f-f4a4932d57e2" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/00d99bc9-18f6-471e-b562-3361b5613c5b" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/12caad72-45f0-4a2c-bedb-41e65b8d3b96" />


------------------------------------------------------------
# Multicast
-----------------------------------------------------------
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6c5f2fce-d1a2-404b-b5ae-8708b12ced5d" />

- 유니캐스트 통신

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4a7e9e29-680e-443c-82f1-4091016c39fb" />

- 브로드캐스트 통신
  - 문제점
    - direct broadcast 기능을 활성화 해야 함
    - 수신을 원하지 않는 호스트가, 패킷을 수신 받고 삭제하는 작업을 거쳐야함

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/01531194-94ba-4094-9079-515108456d49" />

- 멀티캐스트 통신
  - 브로드캐스트 처럼, 모든 호스트가 수신을 받는것이 기본 동작
  - 수신을 원하지 않는 호스트는, L2단에서 패킷을 버린다
  - IGMP snooping을 이용하면, 수신하고자 하는 호스트 (그룹 가입자)에게만 스트림 전송이 가능하다.
 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2be8a708-0af8-41b8-9509-2077dac1e8e8" />

<img width="959" height="540" alt="image" src="https://github.com/user-attachments/assets/98a515fa-bec3-4eb9-9cca-8e764c4fee06" />

<img width="959" height="541" alt="image" src="https://github.com/user-attachments/assets/73336d63-4a39-4ba4-89c0-27300afe9927" />

<img width="1919" height="941" alt="image" src="https://github.com/user-attachments/assets/03089e18-71f8-4135-aeca-364f2694856f" />

<img width="1919" height="940" alt="image" src="https://github.com/user-attachments/assets/63d209bb-5803-4b6c-bc42-2f40f9c16acb" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b3aa91cf-9298-447b-a089-e506d8dbcab6" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/647fe0e7-0a24-4220-a9ac-ec9266905fcf" />

 - igmp querier

<img width="1919" height="936" alt="image" src="https://github.com/user-attachments/assets/6ce7eaa5-e7a1-4e68-8913-59b9108037a4" />

<img width="1919" height="937" alt="image" src="https://github.com/user-attachments/assets/fd3572c0-8fd9-4b0b-8ae1-9e62cc0138a0" />

<img width="1919" height="938" alt="image" src="https://github.com/user-attachments/assets/d7c332ec-d4d1-426f-89db-577ee8544800" />

<img width="1919" height="938" alt="image" src="https://github.com/user-attachments/assets/3852b338-90b2-4797-a4dd-7269c80bc5a3" />

<img width="1919" height="936" alt="image" src="https://github.com/user-attachments/assets/90e6a87e-4944-4bb1-ab74-047bdd94ea17" />

<img width="1919" height="937" alt="image" src="https://github.com/user-attachments/assets/f2da5670-a1ec-4a8d-8b2e-d97286b7a140" />

<img width="1919" height="939" alt="image" src="https://github.com/user-attachments/assets/060dd0b1-e4f4-4a6a-ad86-286211d8c6ad" />

<img width="1919" height="938" alt="image" src="https://github.com/user-attachments/assets/0c77f301-0c04-4de9-b5aa-a17fdbeaf11e" />

<img width="1919" height="936" alt="image" src="https://github.com/user-attachments/assets/b43c8fab-4f10-4f0b-99f7-c9b7da53a5b7" />











