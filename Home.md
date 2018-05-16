## xymaplibrary库文档说明

1. 百度sdk版本
2. 类说明
3. 使用说明


----------


#### **1.1 sdk版本**
* liblocSDK7b.so
* libindoor.so
* libBaiduMapSDK_map_v4_5_2.so
* libBaiduMapSDK_base_v4_5_2.so
* BaiduLBS_Android.jar

以上so和jar都是V4_5_2版本的，可能和以前版本不兼容，慎换


----------


#### **1.2 类介绍版本**
![这里写图片描述](https://img-blog.csdn.net/20180516110812685?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzI1OTg0MDE1/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

点位聚合库:请勿做更改


----------


#### **1.3类库的使用**
使用定位，或者地图的时候，直接继承BaseMapActivity或者BaseLocationActivity。
receiveLocation方法是定位的回调。例如：
![这里写图片描述](https://img-blog.csdn.net/20180516115351324?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzI1OTg0MDE1/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)


#### **1.3.1点位聚合介绍**

结合demo.中的AddMapMarkActivity描述：
完成聚合功能的步骤：

1.定义的数据体ClusterBaiduItem ，点击mark的时候回调方法中会携带ClusterBaiduItem对象。例如：
![这里写图片描述](https://img-blog.csdn.net/20180516115928180?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzI1OTg0MDE1/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

2.DefaultClusterRenderers 是聚合的算法,绘制Mark核心类。这里不要改动其他的。只更改下icon,TextSize,Color 这样的属性

3.设置要绘制的数据源    ClusterManager< ClusterBaiduItem> mClusterManager; 类似于adapter的 数据源。

4.  数据源设置完毕，调用mClusterManager.cluster();//开始绘制

```java

 mMapView.setVisibility(View.VISIBLE);
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.5428895303695,113.94907076522427)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.53816666,113.94979804191999)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.54198669,113.94898492)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.542949955772668,113.95141646489829)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng( 22.541169408993576,113.94813141106227)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.54037623,113.94970470373528)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.541099641645727,113.9480988479445)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.54199162834515,113.95087404269279)));
        mClusterBaiduItems.add(new ClusterBaiduItem(new LatLng(22.541830644861503,113.94984904853647)));
        mMarkerManager = new MarkerManager(mBaiduMap);//图标管理器
        //聚合与渲染管理器
        mClusterManager = new ClusterManager<>(this, mBaiduMap, mMarkerManager);
        mBaiduMap.setOnMapStatusChangeListener(mClusterManager);//mClusterManager 实现了接口所以可以直接这样
        //mBaiduMap.setOnMapLoadedCallback(this);地图加载完成回调
        mClusterManager.addItems(mClusterBaiduItems);//添加等待绘制的model
        mClusterManager.cluster();//开始绘制
        initListener();//添加聚合监听
```
