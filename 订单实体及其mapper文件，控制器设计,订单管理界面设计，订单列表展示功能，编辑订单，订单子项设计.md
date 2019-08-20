首先创建订单实体：

    @Component
    public class Order {
	//描述订单状态
	public static int ORDER_STATUS_WAITING=0;//待发货
	public static int ORDER_STATUS_SENT=1;//已发货
	public static int ORDER_STATUS_FINISH=2;//已收货
	
	private Long id;//订单id
	private String sn;//订单编号
	private Long userId;//所属用户id
	private String address;//收货地址
	private Double money;//订单总价
	private int productNum;//订单商品数
	private int status;//订单状态
	private String remark;//订单备注
	private Date createTime;//添加时间
	//生成非静态属性的get和set方法，也就是id~createTime这几个属性
	
      }

编写OrderService：

    @Service
    public interface OrderService {
	public int add(Order order);
	public int edit(Order order);
	public int delete(Long id);
	public List<Order> findList(Map<String, Object> queryMap);
	public Integer getTotal(Map<String, Object> queryMap);
	public Order findById(Long id);
        public List<OrderItem> findOrderItemList(Long orderId);//根据订单号查询订单子项
    }

订单子项的实体是：

    @Component
    public class OrderItem {
	private Long id;//订单子项id
	private Long orderId;//所属订单id
	private Long productId;//图书id
	private String name;//图书名称
	private String imageUrl;//图书主图
	private Double price;//图书价格
	private int num;//图书数量
	private Double money;//金额
        //生成get和set方法
    }

同理编写service,serviceImpl.

编写orderMapper:

      <mapper namespace="com.you.a.dao.common.OrderDao">
  
  	<insert id="add" parameterType="com.you.a.entity.common.Order">
  		insert into orders(id,sn,userId,address,money,productNum,status,remark,createTime) values(null,#{sn},#{userId},#{address},#{money},#{productNum},#{status},#{remark},#{createTime})
  	</insert>
  	
  	<update id="edit" parameterType="com.you.a.entity.common.Order">
  		update orders set address=#{address},money=#{money},status=#{status},remark=#{remark} where id=#{id}
  	</update>
  	
  	<select id="findList" parameterType="Map" resultType="com.you.a.entity.common.Order">
  		select * from orders where 1=1 
  		<if test="sn != null">
  			and sn like '%${sn}%' 
  		</if>
  		<if test="userId != null">
  			and userId=#{userId} 
  		</if>
  		<if test="status != null">
  			and status=#{status} 
  		</if>
  		<if test="moneyMin != null">
  			and money &gt; #{moneyMin} 
  		</if>
  		<if test="moneyMax != null">
  			and money &lt; #{moneyMax} 
  		</if>
  		<if test="orderBy != null and sort != null">
  			order by ${orderBy} ${sort} 
  		</if>
  		<if test="offset != null and pageSize != null">
  			limit #{offset},#{pageSize}
  		</if>
  	</select>
  	
  	<select id="getTotal" parameterType="Map" resultType="Integer">
  		select count(*) from orders where 1=1 
  		<if test="sn != null">
  			and sn like '%${sn}%' 
  		</if>
  		<if test="userId != null">
  			and userId=#{userId} 
  		</if>
  		<if test="status != null">
  			and status=#{status} 
  		</if>
  		<if test="moneyMin != null">
  			and money &gt; #{moneyMin} 
  		</if>
  		<if test="moneyMax != null">
  			and money &lt; #{moneyMax} 
  		</if>
  	</select>
  	
  	<select id="findById" parameterType="Long" resultType="com.you.a.entity.common.Order">
  		select * from orders where id=#{value}
  	</select>

    <select id="findOrderItemList" parameterType="Long" resultType="com.you.a.entity.common.OrderItem">
  		select * from order_item where orderId=#{value}
    </select>
  	
  	<delete id="delete" parameterType="String">
  		delete from orders where id in(${value})
  	</delete>
    </mapper>

注意这里表名取成orders,因为order是sql的关键字

新建表orders:

    id,integer,11,不允许为空，主键，自动递增
    sn,varchar,32,不允许为空，utf8,utf8_general_ci
    userId,integer,11,不允许为空
    address,varchar,128,不允许为空，utf8,utf8_general_ci
    money,double,长度8,小数点2，不允许为空，默认0
    pruductNum,int,5，不允许为空，默认0
    status,int,2,不允许为空，默认0
    remark,varchar,128,允许为空，utf8,utf8_general_ci
    createTime,datetime,允许为空
    外键：栏位userId,参考数据库db_online_bookshop,参考表account,参考栏位id，删除时RESTRICT,更新时RESTRICT

新建order_item表，设置栏位外键等，如下图，不赘述。productId是图书的id，orderId是选中订单的id，订单子项的查询流程是：根据选中订单的id，到order_item表中找orderId=id的数据项，这些项就是该订单的详细信息

![book2](https://github.com/alan6frey/OnlineBookShop/blob/master/images/book2.png)

![book3](https://github.com/alan6frey/OnlineBookShop/blob/master/images/book3.png)

编辑订单的功能和以前的设计很类似，不赘述。

介绍一下查看订单子项的功能：

先明确一下订单子项就是选中某个订单后，点击查看订单，出来的订单详细信息，如下两图：

![book4](https://github.com/alan6frey/OnlineBookShop/blob/master/images/book4.png)

![book5](https://github.com/alan6frey/OnlineBookShop/blob/master/images/book5.png)

点击查看订单按钮后，跳转到以下函数

    function openView(){
		var item = $('#data-datagrid').datagrid('getSelected');
		if(item==null||item.length==0){
			$.messager.alert('信息提示','请选择要编辑的数据！','info');	
			return;
		}
		$('#view-dialog').dialog({
			closed: false,
			modal:true,
            title: "查看订单信息",
            buttons: [{
                text: '确定',
                iconCls: 'icon-ok',
                handler: function () {
                    $('#view-dialog').dialog('close');                    
                }
            }, {
                text: '取消',
                iconCls: 'icon-cancel',
                handler: function () {
                    $('#view-dialog').dialog('close');                    
                }
            }],
            onBeforeOpen:function(){
            	$('#order-item-datagrid').datagrid({
            		url:'get_item_list?orderId='+item.id,	
            		nowrap:false,
            		columns:[[
            			{ field:'id',title:'ID'},
            			{ field:'imageUrl',title:'图书图片',width:136,formatter:function(value,index,row){
            				return '<img src='+value+' width="136px">';
            			}},
            			{ field:'name',title:'图书名称',width:136},
            			{ field:'price',title:'图书单价',width:100,sortable:true},
            			{ field:'num',title:'图书数量',width:100,sortable:true},
            			{ field:'money',title:'金额',width:100,sortable:true}
            		]]
            	});
            }
        });
	}

该函数根据url:'get_item_list?orderId='+item.id到下面函数取订单子项的数据，并传orderId为当前选中订单的id:

    @RequestMapping(value="/get_item_list",method=RequestMethod.POST)
	@ResponseBody
	public Map<String, Object> itemList(Long orderId){
		Map<String, Object> ret=new HashMap<String, Object>();
		ret.put("rows", orderService.findOrderItemList(orderId));
		return ret;
	}

然后打开显示订单子项的窗口：

    <div id="view-dialog" class="easyui-dialog" data-options="closed:true,iconCls:'icon-save'" style="width:600px;height:600px;">
     <table id="order-item-datagrid" class="easyui-datagrid" style="width:560px;height:560px;">
     	<thead>
     		<tr>
     			<th field="id">ID</th>
     			<th field="imageUrl" data-options="width:136">图书图片</th>
     			<th field="name" data-options="width:100">图书名称</th>
     			<th field="num" data-options="width:100">图书数量</th>
     			<th field="price" data-options="width:100">图书单价</th>
     			<th field="money" data-options="width:100">金额</th>
     		</tr>
     	</thead>
     </table>
    </div>

中间那些th应该没什么用了，被column里的覆盖掉了 

现在先不设计创建一个订单后，订单子项就自动创建出来，因为这应该是用户下单后自动的过程，我们现在还没有设计展示给用户的界面，只是在设计展示给管理人员的界面，所以这个功能以后再说

