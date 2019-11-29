@startuml

participant "Game Client" as gc
participant "LCX SDK(C#)" as lsdkc
participant "LCX SDK(Native)" as lsdkn
participant "Store API" as sa
participant "Store Server" as ss
participant "LCX Server" as ls
participant "Game Server" as gs

gc -> lsdkc : call SDK API "Get Product list"
lsdkc -> ls : call Web API to get product list from LCX server
ls -> lsdkc : return product list of LCX server (This information includes amount of in-game currency, and in CN store, also includes price)
lsdkc -> lsdkn : call internal API to get product list from Store
lsdkn -> sa : call Store API to get product list from Store
sa -> ss : get product list from sever? (This is black box process)
ss -> sa : return product list of store (This is black box process)
sa -> lsdkn : return product list of store
lsdkn -> lsdkc : return product list of store (This information includes accurate price)
lsdkc -> lsdkc : fetch product list of store and LCX server.
lsdkc -> gc : return product list

