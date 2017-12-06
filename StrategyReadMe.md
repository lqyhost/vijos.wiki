修改日志
=======

2017.12.4 创建策略帮助文档 by qliu

2017.12.5 添加Q&A by qliu


策略逻辑
=======

功夫交易系统是一个基于内存数据库的多线程系统，策略通过注册行情和交易获得行情信息和交易执行功能。

同时交易系统是一个多账户多策略交易系统，系统底层逻辑保证了每个策略收到自己独立的交易回报，并且系统内部集成了策略持仓管理，保障每个策略拥有独立的实时持仓。

交易系统封装了策略内部过程，只将初始化函数、持仓返回函数、行情返回函数、报单返回函数、成交返回函数以及错误返回函数暴露给用户，用户只需要在这些函数中实现自己的策略逻辑即可。

* 用户可以在初始化函数中完成自己需要的初始化操作，一般这部分操作包括，注册行情柜台和交易柜台，订阅行情，添加回调函数，设置自定义变量等。  

* 策略完成调用完初始化以后，如果注册了交易柜台且交易柜台连接正常，首先会收到一次request_id等于-1的持仓回报，如果之前策略有运行过，则传回上次策略交易结束的持仓，如果策略是首次运行，会收到一个None持仓。如果交易柜台没有启动或者意外退出了，则不会收到request_id等于-1的持仓回报。使用该项可以辅助确认策略是在交易柜台连接正常的情况下才运行。  

* 交易触发可以有行情触发，时间触发和混合触发三种方式，行情触发可以通过ticker行情和bar行情触发，这两种行情都可以通过在初始化时订阅实现

* 交易逻辑如果要通过报单交易情况来处理，可以添加在报单返回和成交返回函数中。

* 策略底层会根据成交回报更新策略持仓，可以随时通过get_pos获得

策略基本回调实现示例
==================
策略回调函数可以在安装了交易系统的环境下运行如下命令查看，以下只介绍了常用的策略回调函数。

特别要注意的是，策略实现中context是调用各种功能函数的接口，也是容纳各种自定义数据的全局变量。  

```
wingchun help function
```

初始化函数initialize

本函数会在策略运行之初被执行，推荐在其中完成行情柜台和交易柜台注册、订阅行情、添加回调函数、设置自定义变量等操作

示例中演示了：策略初始化时，注册了CTP行情和交易，订阅了CTP的两个合约，同时注册了时间范围内分钟线数据，并且定义了一个自定义变量。完成这些工作以后，策略会在后面收到行情时触发on_ticker, on_bar函数，用户可以根据需要在这些函数中实现自己的交易逻辑。

如果策略不需要ticker数据，可以不用实现on_ticker函数。或则策略需要多种bar数据，可以多次调用register_bar函数，不同的分钟线数据可以在on_bar函数中通过min_interval参数来区分。

SOURCE等常量定义可以使用"wingchun help constant"命令查看

```
def initialize(context):
    context.add_md(source=SOURCE.CTP)
    context.add_td(source=SOURCE.CTP)
    context.subscribe(["rb1801","rb1803"], source=SOURCE.CTP)
    context.register_bar(source=SOURCE.CTP, min_interval=1, start_time="09:00:00", end_time="22:30:00")
    context.pos_need_set = True
    context.my_data = []
```

持仓返回函数

本函数会在策略注册交易以后被执行一次，这次request_id=-1，pos_handler为策略持仓（如果策略之前运行过，如策略首次运行，则pos_handler=None）
之后在策略查询持仓获得账户持仓返回时会被调用  

pos_handler数据结构PosHandler可以使用"wingchun help class"命令查看  

示例中演示了，如果策略首次运行（pos_handler）则查询账户持仓，并在收到查询账户持仓以后，将账户持仓set为策略持仓。set之后将标记修改False，之后查询持仓返回则将持仓打印到debug log中。

如果要在一个账户下运行多个策略，可以使用wingchun pos 工具手动分仓，使用方法可以使用wingchun help pos查看帮助

```
def on_pos(context, pos_handler, request_id, source, rcv_time):
    if request_id == -1:
        if pos_handler is None:
            context.req_pos(source=SOURCE_INDEX)
    elif context.pos_need_set:
        context.set_pos(context.new_pos(source=SOURCE_INDEX), source=SOURCE_INDEX)
        context.pos_need_set = False
    else:
        context.log_debug("[POS]on_pos: {}".format(pos_handler.dump()))
```

ticker行情函数

本函数在策略订阅了行情，收到行情的时候被执行。

market_data数据结构LFMarketDataField可以使用"wingchun help class"命令查看

```
def on_tick(context, market_data, source, rcv_time):
    context.log_info("[TICKER] (T){market_data.InstrumentID} (L){} (BP1){} (BV1){} (AP1){} (AV1){}".format(
                      market_data.InstrumentID, market_data.LastPrice, market_data.BidPrice1, market_data.BidVolume1,
                      market_data.AskPrice1, market_data.AskVolume1))
    rid = context.insert_limit_order(source=SOURCE.CTP, ticker=market_data.InstrumentID, exchange_id=context.exchange, 
                                     price=md.UpperLimitPrice, volume=1, direction=DIRECTION.Buy, offset=OFFSET.Open)
```

bar行情函数

本函数在策略订阅了行情和bar数据时，收到bar的时候被执行。

bars是一个list，其数据项数据结构LFBarMarketDataField可以使用"wingchun help class"命令查看

```
def on_bar(context, bars, min_interval, source, nano):
    for key in bars:
        context.log_info("[BAR] (T){} (O){} (C){} (L){} (H){} (V){}".format(bars[key].InstrumentID, bars[key].Open, 
                         bars[key].Close, bars[key].Low, bars[key].High, bars[key].Volume))
```

下单回报函数

本函数在下单以后，交易所发回下单回报的时候被执行，示例中只是将收到的信息打印出来了，用户可以根据自己的需求定义处理逻辑。

rtn_order数据结构LFRtnOrderField可以使用"wingchun help class"命令查看。

order_id与执行下单函数返回的rid相同，可以用于判断返回是来自哪个下单。

策略内部处理保证了在多策略的情况下，一个策略只会收到自己下出的订单的下单回报。

```
def on_rtn_order(context, rtn_order, order_id, source, rcv_time):
    context.log_info("[RTN_ORDER] (RID){} (T){} (P){} (VTRD){} (VTOT){} (D){} (O){} (STATUS){}.format(
                     order_id, rtn_order.InstrumentID, rtn_order.VolumeTraded, rtn_order.VolumeTotal, 
                     rtn_order.Direction, rtn_order.OffsetFlag, rtn_order.OrderStatus)")
```

成交回报函数

本函数在下单以后，订单在交易所被撮合有成交的时候被执行，示例中只是将收到的信息打印出来了，用户可以根据自己的需求定义处理逻辑

rtn_order数据结构LFRtnOrderField可以使用"wingchun help class"命令查看

order_id与执行下单函数返回的rid相同，可以用于判断返回是来自哪个下单。

策略内部处理保证了在多策略的情况下，一个策略只会收到自己下出的订单的下单回报

```
def on_rtn_trade(context, rtn_trade, order_id, source, rcv_time):
    context.log_info("[RTN_TRADE] (RID){} (T){} (P){} (V){} (D){} (O){}".format(rtn_trade.InstrumentID,
                     order_id, rtn_trade.Price, rtn_trade.Volume, rtn_trade.Direction, rtn_trade.OffsetFlag))
```

除了以上函数外，还有：

on_error，错误被触发，比如订单不合法等情况的时候被执行

on_switch_day，在用户定义的换天时间点被执行，在交易需要连续运行的时候可以使用。



策略常用功能函数示例
=================
策略常用的函数功能函数通过context调用，用于实现：
* 连接行情和交易
* 各种类型下单以及查询(账户)持仓
* 策略持仓操作
* 添加不同类型回调函数
* 日志函数

具体使用方法可以使用wingchun help context查询

连接行情和交易
============

功夫系统支持多行情多交易连接，在初始化时需要使用context.add_md和context.add_td添加行情和交易。
```
context.add_md(source=SOURCE.CTP)
context.add_td(source=SOURCE.CTP)
```

各种类型的下单函数和查询账户持仓
===========================

下单函数包括下限价单、市价单（交易所支持的情况下，本处只是举例），fak下单，fok下单。下单函数都会返回一个整型rid，在策略中唯一标识一个订单。在下单回报函数和成交回报函数中的order_id即该标识

下单参数一般包括接口，合约，交易所，价格（限价），数量，买卖方向，开平方向

撤单函数包括接口和要撤销的订单的rid。

```
context.insert_limit_order(source=SOURCE.CTP, ticker='rb1805', exchange_id=EXCHANGE.SHFE, 
                           price=6003.0, volume=1, direction=DIRECTION.Buy, offset=OFFSET.Open)
context.insert_market_order(source=SOURCE.CTP, ticker='rb1805', exchange_id=EXCHANGE.SHFE, 
                            volume=1, direction=DIRECTION.Buy, offset=OFFSET.Open)
context.insert_fok_order(source=SOURCE.CTP, ticker='rb1805', exchange_id=EXCHANGE.SHFE, 
                         price=6003.0, volume=1, direction=DIRECTION.Buy, offset=OFFSET.Open)
context.insert_fak_order(source=SOURCE.CTP, ticker='rb1805', exchange_id=EXCHANGE.SHFE, 
                         price=6003.0, volume=1, direction=DIRECTION.Buy, offset=OFFSET.Open)                     
context.cancel_order(source=SOURCE.CTP, order_id=rid)
context.req_pos(source=SOURCE_INDEX)
```

策略持仓操作
==========

策略持仓操作包含了获取策略持仓和设置策略持仓，使用了一个基础类为PosHandler，可以使用"wingchun help class"命令查看

set_pos函数将pos持仓数据(类型为PosHandler)设置为本策略的策略持仓，本函数可在首次运行需要设置持仓为空或者设置为账户持仓时可以使用。

get_pos函数会返回策略在该source上的持仓，返回数据类型为PosHandler，PosHandler数据格式和函数可以使用wingchun 

new_pos函数返回一个空持仓，可以用于上文中设置策略初始持仓为空的情况。

```
context.set_pos(pos_handler=pos, source=SOURCE.CTP)
context.get_pos(source=SOURCE.CTP)
context.new_pos(source=SOURCE.CTP)
```

使用不同的方式添加回调，根据回调时间计法不同和是否带context参数一共六个，以下函数意义分别为：

在1511943580122869902纳秒时间点回调call_back()函数

在当前时间十秒后，回调call_back()函数

在1511943580122869902纳秒时间点回调call_back_c(context)函数

在当前时间十秒后，回调call_back_c(context)函数

在下一个'14:50:00'，回调call_back()函数

在下一个'14:50:00'，回调call_back_c(context)函数

```
context.insert_func_at(nano=1511943580122869902, function=call_back)
context.insert_func_after(seconds=10, function=call_back_c)
context.insert_func_at_c(nano=1511943580122869902, function=call_back)
context.insert_func_after_c(seconds=10, function=call_back_c)
context.insert_func_at_next(time='14:50:00', function=call_back)
context.insert_func_at_next_c(time='14:50:00', function=call_back_c)
```


查询帮助的方法
============

在安装了kungfu开源交易系统的环境下，可以使用wingchun help来获取完整的python策略的帮助，熟练掌握wingchun help可以大大提高策略实现效率。

wingchun help包含的主要内容如下：
行情交易柜台连接方式（之一），python策略运行命令
直接读写策略持仓的方法以及实时获取策略下单、成交以及交易统计数据的方法
系统暴露给策略的功能函数接口context，实现策略逻辑的回调函数function，策略中数据结构的定义class，常量定义constant

```
wingchun md ${gateway_name} // run market data engine on gateway_name (eg: ctp)
wingchun td ${gateway_name} // run trade engine on gateway_name (eg: ctp)
wingchun strategy -n ${strategy_name} -p ${py_file_path} // run strategy in py_file_path

wingchun pos -t get/set -n ${strategy_name} -s ${source_index} // get/set strategy internal position
wingchun report -n ${strategy_name} -s ${start_time} -e ${end_time} -a // report strategy latency

wingchun help context  // context usage details
wingchun help function // functions that can be override in py_file_path
wingchun help class    // internal data structure usage.
wingchun help constant // internal constants.

wingchun help pos      // help "wingchun pos" usage
wingchun help report   // help "wingchun report" usage
```

Q&A
===

Q:如何开始自己的第一个策略？

A:建议首先通过结合帮助和py_demo目录下demo策略，熟悉策略框架，然后在basic_usage.py的回调函数中打印收到的数据，了解收到的数据内容。然后调用功能函数，实现订阅，查持仓，下单，添加回调函数等。在此基础上，实现自己的交易算法。

Q:为什么py_demo里面的策略运行了但是什么输出也没有，感觉像是卡住了。

A：py_demo里面的代码，除了band_demo_strategy.py是一个完整的策略之外，其他策略都是单项或者简单功能展示，而kungfu交易系统是多账户多策略系统，策略如果首次运行，需要set策略的持仓。demo中initial_pos_test正是演示的这个过程。所以按照如下顺序执行就没有问题了。

Q:为什么策略运行会报"RuntimeError: cannot register client: strategy_name "错误

A:这是因为已经有一个同名策略在运行了。可以参考下面的如何关闭策略，先关闭同名策略，然后继续启动，或者换一个名字。
功夫交易系统中启动策略是-n参数后面的名字是策略的唯一标识，同一时刻，不能有两个同名的策略，所以

Q:为什么策略demo运行起来什么返回都没有？

A：可能是系统的内存数据库服务并没有启动起来，可以使用systemctl status kungfu查看交易系统是否启动，或者使用kungfuctl查看其中yjj状态是否正常，如果状态不正常可以重启kungfu，重启kungfu以后要记得启动md和td连接，然后再启动交易。

Q:如果只需要订阅应该如何实现？

A:可以写一个只包含订阅功能的策略实现订阅功能，可以将订阅列表直接添加在代码中，也可以从外部数据导入。数据订阅后，只要wingchunctl中的md不关闭，系统每天会自动订阅之前订阅过的数据。比如：

```
#file sub.py
#run: wingchun strategy -n SUB -p sub.py

def initialize(context):
    context.add_md(source=SOURCE.CTP)
    context.subscribe(["rb1801","rb1803","IC1801"], source=SOURCE.CTP)
```

Q:如何判断策略状态正常？

A:一般的策略启动以后应收到如下两行数据表明策略启动正常，并成功从td获得自己的历史持仓。
如果需要看到自己的策略持续运行的状态，可以将部分过程信息使用log工具输出出来。
如果策略是后台运行的，可以在/shraed/kungfu/log/strategy/中查看对应的log信息，通过log判断策略执行情况。
还可以通过yjj status命令查看策略是否注册成功，是否成功连接到td和md

Q:如果有多个账户，如何设置保证策略是在某账户下交易的？

A:在多个账户的情况下，如果不做任何设置，策略默认执行在默认账户下（在kungfu.json中可以看到账户中的default项目），如果要将策略添加在某个账户下，需要将策略名（-n参数后的名字）添加到client中。

Q:如何关闭策略？

A：如果在shell中前台运行策略，可以使用Ctrl+c关闭。如果策略是后台运行，或者shell连接中断了，可以使用yjj status,查看pid中策略对应的pid号，使用kill 杀掉对应的进程（可能出现权限不足的情况，杀掉以后需要再次检查）。

Q:为什么运行了策略，但是导出数据为空?

A:首先需要看这个策略是否成功运行了，策略前台运行是有相应的日志输出的。还需要检查系统


Q:功夫交易系统可以做回测吗？

A:目前不包括回测

Q:为什么我测试得到的系统延时较大?

A:要达到较好的性能，需要在性能较好的物理服务器上，采用核隔离和绑核操作，保证交易系统资源不被占用的情况下达到的

Q:使用CTP连接延时抖动很大，功夫交易系统达到高速是否有意义?

A:首先功夫提供的是一个开源的框架，使用这个系统你可以准确的得到系统内部的延时，这对标准化评估策略是有意义的。其次功夫交易系统标准版也提供了更多其他更为稳定和极速的接口。再次，不考虑速度优势，功夫交易系统也是一个稳定好用的交易系统。

Q:感觉没有文档无从下手?

A:我们提供了策略文档来说明策略逻辑，提供了系统文档说明系统逻辑和运维方法，demo中也添加了功能注释，详细的函数和类型介绍可以使用"wingchun help"具体查阅，如果有不理解的地方可以在github上或讨论群中提出。

Q:我可以在哪些地方获得系统维护信息?

A:使用systemctl status kungfu你可以查看交易系统是否启动
使用kungfuctl可以查看各个服务项是否启动
在/shraed/kungfu/log目录下有page_engine.log md_engine.log trade_engine.log分别为内存服务日志，行情服务日志，交易服务日志，可以帮助你判断系统状态和错误原因。
在/shraed/kungfu/log/wingchun中还有更详细的日志信息
使用yjj status可以帮助你查看当前运行的服务项和策略信息，从其中的pid部分可以看到各进程的pid号，便于进行管理操作。

Q:要达到系统更低延迟需要做哪些操作？

A:首先要准备一台性能优良的物理机，安装交易系统。
对内核进行隔离，具体可搜索关键字"isolcpus"，然后重启物理机实现核隔离，重启后应检查核隔离是否成功
在目录/opt/kungfu/master/etc/supervisor/conf.d下修改启动项配置，在command= /opt...的等号后添加""taskset -c core_number"为不同的服务绑定不同的核
功夫交易系统核行情交易服项目
编译用于测试的C++策略，使用绑核方式启动策略
使用wingchun report工具统计数据