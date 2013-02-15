[[部件|Component]]

{{toc}}

h1. 部件的參數


h2. 目前部件清單

h3. 部件

# UnitIntagraty
# Sensor(...) : 目前只能有一個，還沒想出多個的做法
# Weapon_(...) : 包含牽引光束
# Shield_(...) 
# ImpulseEngine_(...) 

h3. 標準參數

# AuxiliaryEnergy : 補助能源
# ImpulseEngineSpeed : 脈衝引擎速度
# ImpulseEngineRatio : 脈衝引擎速度節流閥
# ImpulseEngineAngularSpeed : 脈衝引擎角速度
# ImpulseEngineAngularRatio : 脈衝引擎角速度節流閥

h3. 附加script

<pre>
<AddComponent name="AI_RandomMove" />
</pre>

# 除了prefab上面的script外另外安裝的script
# 其參數必須由關卡檔內的補助資料來取得

h3. 部件的能源

<pre>
<energy min="0" max="10" std="5" />
</pre>

# 能源採用絕對值 : 投注在這個部件上的能源數值
# 能源會影響功效,是使用能源比來乘上目前功效值。
# 所以能源比可以超過1.0，也因此唯有此參數必須設定std值，來設定標準投注能源量。
# 以此例就是標準投注能源是5點，最高可以投注到10點，也就是提高輸出為2.0。
# 部件初始的能源加上補助能源就是整艘單位所能使用的總能源量，可以使用能源調配介面來自由修改。
# 能源如果設定為0，就是假性下線，該部件功能會關閉。
# 目前還沒有輸出能源引擎的設定

h3. UnitIntagraty 

標定單位的血量
<pre>
		<Component name= "UnitIntagraty" >
			<hp max="30" />
		</Component>
</pre>

h3. 感測器

目前只能有一個，還沒想出多個的做法
<pre>
		<Component name= "Sensor01" >
			<hp min="0" max="10" />
			<energy min="0" max="10" std="5" />
			<generation min="0" max="0.1"/>
			<effect min="0" max="120"/>
		</Component>
</pre>

# 感測器功效是指 感測距離
## UnitSensorSystem能捕捉到的最遠單位
## 攝影機因為感測功效的調整會調整與玩家單位的距離，依照上下限作內差。

h3. 防護罩

<pre>
		<Component name= "Shield_Front02" >
			<hp max="10" />
			<energy max="10" std="5" />			
			<generation max="0.1"/>
			<effect max="2"/>
		</Component>
</pre>

# 防護罩的功效指得是傷害的轉換率
## 當標準傷害4，防護罩的轉換率是2，那麼實際造成的傷害就是4/2=2，防護罩部件會損失2點生命值。
# 目前防護罩會吸收所有的傷害。不會將傷害傳到船殼上

h3. 脈衝引擎

<pre>
		<Component name= "ImpulseEngine_Rear02" >
			<hp max="5" />
			<energy max="10" std="5" />
			<generation max="0.1"/>
			<effect max="1" />
		</Component>
</pre>

# 脈衝引擎的功效是此脈衝引擎提供速度的權重。
# 由於脈衝引擎速度寫死在標準參數裡，所以功效指得是此脈衝引擎對標準速度的權重。
# 當功效調低，權重會下降，速度會下降。
# 當部件下線，該部件就不提供功效，總功效就下降，速度也就會下降。
# 因此調整功效時必須依照各脈衝引擎的相對值而設定。

h3. 武器

<pre>
		<Component name= "Weapon_Phaser_Front02" >
			<hp max="10" />
			<energy max="10" std="5" />
			<generation max="0.1"/>
			<effect max="3.5"/>
			<reloadEnergy max="1" />
			<reloadGeneration max="0.2"/>
		</Component>	
</pre>

# 武器與其他部件不同必須有需填充能源量，及填充能源速度兩個參數
# 目前還沒有將填充能源與部件能源連動，也就是開火不會消耗能源。
# 武器的功效就是標準傷害值
# 牽引光束的功效是最大牽引距離

h3. 補助能源


<pre>
<AuxiliaryEnergy min="0" max="20" init="10" />		
</pre>

# 初始值就是補助能源量
# 最大值是補助能源在介面上的最大值，但由於補助能源的數值存在其他地方，所以最大值並不代表目前補助能源最高可存放的總量。

h3. 脈衝引擎速度

<pre>
<ImpulseEngineSpeed max="16" std="8" />
</pre>

# 脈衝引擎速度由於可以超過標準值，所以必須設定一個最大值，也就是不管怎麼提高輸出，本單位最高的速度就是最大值。
# 標準值就是當船隻節流閥開到最大，然後引擎輸出1.0時，就是標準速度。

h3. 脈衝引擎節流閥

<pre>
<ImpulseEngineRatio min="0" max="1" init="0" />
</pre>

# 最大值為1

h3. 脈衝引擎角速度與角速度節流閥

<pre>
		<ImpulseEngineAngularSpeed min="-3" max="3" init="0" />
		<ImpulseEngineAngularRatio min="-1" max="1" init="0" />
</pre>

# 由於左右轉的關係，最小值不為0