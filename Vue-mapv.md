## 安装mock 
npm install mapv

在目录public 下 index.html 中 引入相关百度地图js（申请相应的百度地图ak）

`<script src="https://api.map.baidu.com/api?v=2.0&ak=BAwfmi8x2mMp5saVqS78qE2N0IPA3aie" type="text/javascript"></script>
    <script src="https://api.map.baidu.com/library/LuShu/1.2/src/LuShu_min.js" type="text/javascript"></script>` 

### html 代码
`<div id="allmap" class="panel-map-baidu" />`

### js 代码
引用mapv `import * as mapv from 'mapv'`

this.map = new BMap.Map('allmap') // 创建Map实例

this.map.centerAndZoom(new BMap.Point(120.29268, 31.912712), 12) // 初始化地图,设置中心点坐标和地图级别

this.map.setCurrentCity('江阴') // 设置地图显示的城市 此项是必须设置的

this.map.enableScrollWheelZoom(true) // 开启鼠标滚轮缩放

设置地图自定义样式

`    this.map.setMapStyle({
        styleJson: [{
          'featureType': 'water',
          'elementType': 'all',
          'stylers': {
            'color': '#044161'
          }
        }, {
          'featureType': 'land',
          'elementType': 'all',
          'stylers': {
            'color': '#091934'
          }
        }, {
          'featureType': 'boundary',
          'elementType': 'geometry',
          'stylers': {
            'color': '#064f85'
          }
        }, {
          'featureType': 'railway',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'highway',
          'elementType': 'geometry',
          'stylers': {
            'color': '#004981'
          }
        }, {
          'featureType': 'highway',
          'elementType': 'geometry.fill',
          'stylers': {
            'color': '#005b96',
            'lightness': 1
          }
        }, {
          'featureType': 'highway',
          'elementType': 'labels',
          'stylers': {
            'visibility': 'on'
          }
        }, {
          'featureType': 'arterial',
          'elementType': 'geometry',
          'stylers': {
            'color': '#004981',
            'lightness': -39
          }
        }, {
          'featureType': 'arterial',
          'elementType': 'geometry.fill',
          'stylers': {
            'color': '#00508b'
          }
        }, {
          'featureType': 'poi',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'green',
          'elementType': 'all',
          'stylers': {
            'color': '#056197',
            'visibility': 'off'
          }
        }, {
          'featureType': 'subway',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'manmade',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'local',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'arterial',
          'elementType': 'labels',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'boundary',
          'elementType': 'geometry.fill',
          'stylers': {
            'color': '#029fd4'
          }
        }, {
          'featureType': 'building',
          'elementType': 'all',
          'stylers': {
            'color': '#1a5787'
          }
        }, {
          'featureType': 'label',
          'elementType': 'all',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'poi',
          'elementType': 'labels.text.fill',
          'stylers': {
            'color': '#ffffff'
          }
        }, {
          'featureType': 'poi',
          'elementType': 'labels.text.stroke',
          'stylers': {
            'color': '#1e1c1c'
          }
        }, {
          'featureType': 'administrative',
          'elementType': 'labels',
          'stylers': {
            'visibility': 'off'
          }
        }, {
          'featureType': 'road',
          'elementType': 'labels',
          'stylers': {
            'visibility': 'off'
          }
        }]
      })`

构造数据

`// 构造数据
      var data = []
      var timeData = []
      function curive(fromPoint, endPoint) {
        var curve = mapv.utilCurve.getPoints([fromPoint, endPoint])
        for (let j = 0; j < curve.length; j++) {
          timeData.push({
            geometry: {
              type: 'Point',
              coordinates: curve[j]
            },
            count: 1,
            time: j
          })
        }
        data.push({
          geometry: {
            type: 'LineString',
            coordinates: curve
            // coordinates: [[fromCenter.lng, fromCenter.lat], [toCenter.lng, toCenter.lat]]
          },
          count: 30 * Math.random()
        })
      }

      this.formData.list_gj.value.forEach(d => {
        let start, end
        this.getAddress(d.from).then(rs => {
          start = rs
          this.getAddress(d.to).then(im => {
            end = im
            curive(start, end)
          }).catch(_ => {
          })
        }).catch(_ => {
        })
      })`


`getAddress(item) { //根据地址获取经纬度
      return new Promise((resolve, reject) => {
        let addr, address, toDddr, toDddress, start, end
        var mycoder = new BMap.Geocoder()
        if (item.city) {
          const city = JSON.parse(item.city)
          const pName = city.pName || ''
          const cName = city.cName || ''
          const qName = city.qName || ''
          addr = pName + cName + qName
        }
        address = addr + item.address
        // 将地址解析结果显示在地图上,并调整地图视野
        mycoder.getPoint(address, function(point) {
          if (point) {
            start = {
              lng: point.lng,
              lat: point.lat
            }
            return resolve(start)
          } else {
            return reject(false)
          }
        }, addr)
      })
    },`

设置样式
`var options = {
        strokeStyle: 'rgba(0, 186, 224, 0.5)',
        globalCompositeOperation: 'lighter',
        shadowColor: 'rgba(0, 186, 224, 1)',
        shadowBlur: 10,
        methods: {
          click: function(item) {
          }
        },
        lineWidth: 3,
        draw: 'simple'
      }
      var timeOptions = {
        fillStyle: 'rgba(255, 250, 250, 0.9)',
        size: 3,
        animation: {
          type: 'time',
          stepsRange: {
            start: 0,
            end: 100
          },
          trails: 1,
          duration: 5
        },
        draw: 'simple'
      }`

 生成

 var dataSet = new mapv.DataSet(data)

 var mapvLayer = new mapv.baiduMapLayer(this.map, dataSet, options)

 var timeSet = new mapv.DataSet(timeData)

 var timeLayer = new mapv.baiduMapLayer(this.map, timeSet, timeOptions)








