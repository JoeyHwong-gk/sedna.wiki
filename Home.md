<!--
    THIS EXAMPLE WAS DOWNLOADED FROM https://echarts.apache.org/examples/zh/editor.html?c=pie-roseType-simple
-->
<!DOCTYPE html>
<html style="height: 100%">
    <head>
        <meta charset="utf-8">
    </head>
    <body style="height: 100%; margin: 0">
        <div id="container" style="height: 100%"></div>

        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-nightly@5.1.2-dev.20210512/dist/echarts.min.js"></script>
        <!-- Uncomment this line if you want to dataTool extension
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-nightly@5.1.2-dev.20210512/dist/extension/dataTool.min.js"></script>
        -->
        <!-- Uncomment this line if you want to use gl extension
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-gl@2/dist/echarts-gl.min.js"></script>
        -->
        <!-- Uncomment this line if you want to echarts-stat extension
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-stat@latest/dist/ecStat.min.js"></script>
        -->
        <!-- Uncomment this line if you want to use map
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-nightly@5.1.2-dev.20210512/map/js/china.js"></script>
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-nightly@5.1.2-dev.20210512/map/js/world.js"></script>
        -->
        <!-- Uncomment these two lines if you want to use bmap extension
        <script type="text/javascript" src="https://api.map.baidu.com/api?v=2.0&ak=<Your Key Here>"></script>
        <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/echarts-nightly@5.1.2-dev.20210512/dist/extension/bmap.min.js"></script>
        -->

        <script type="text/javascript">
var dom = document.getElementById("container");
var myChart = echarts.init(dom);
var app = {};

var option;



option = {

    toolbox: {
        show: true,
        feature: {
            mark: {show: true},
            dataView: {show: true, readOnly: false},
            restore: {show: true},
            saveAsImage: {show: true}
        }
    },
    series: [
        {
            name: '面积模式',
            type: 'pie',
            radius: [50, 250],
            center: ['50%', '50%'],
            roseType: 'area',
            itemStyle: {
                borderRadius: 8
            },
            labelLine: {
                length: 30,
            },
            label: {
                formatter: '{b|{b}：}{c} % ',
                backgroundColor: '#F6F8FC',
                borderColor: '#8C8D8E',
                borderWidth: 1,
                borderRadius: 4,
                
                rich: {
                    a: {
                        color: '#6E7079',
                        lineHeight: 22,
                        align: 'center'
                    },
                    hr: {
                        borderColor: '#8C8D8E',
                        width: '100%',
                        borderWidth: 1,
                        height: 0
                    },
                    b: {
                        color: '#4C5058',
                        fontSize: 14,
                        fontWeight: 'bold',
                        lineHeight: 33
                    },
                    per: {
                        color: '#fff',
                        backgroundColor: '#4C5058',
                        padding: [3, 4],
                        borderRadius: 4
                    }
                }
            },
            data: [
                {'name': 'Ahmedabad', 'value': 9.449},
{'name': 'Alameda', 'value': 2.976},
{'name': 'Athens', 'value': 13.734},
{'name': 'Bandar Abbas', 'value': 1.55},
{'name': 'Bangalore', 'value': 4.11},
{'name': 'Bangkok', 'value': 6.897},
{'name': 'Beijing', 'value': 0.0},
{'name': 'Berkeley', 'value': 7.192},
{'name': 'Brisbane', 'value': 2.041},
{'name': 'Chennai', 'value': 9.756},
{'name': 'Darwin', 'value': 2.74},
{'name': 'Delhi', 'value': 4.651},
{'name': 'Florianopolis', 'value': 3.559},
{'name': 'Guangzhou', 'value': 0.0},
{'name': 'Hampshire', 'value': 0.0},
{'name': 'Harbin', 'value': 7.735},
{'name': 'Honolulu', 'value': 5.531},
{'name': 'Hyderabad', 'value': 4.186},
{'name': 'Ilam', 'value': 7.258},
{'name': 'Jaipur', 'value': 7.471},
{'name': 'Kalgoorlie', 'value': 9.42},
{'name': 'Karlsruhe', 'value': 0.0},
{'name': 'Kota Kinabalu', 'value': 24.038},
{'name': 'London', 'value': 0.704},
{'name': 'Maceio', 'value': 2.137},
{'name': 'Melbourne', 'value': 6.897},
{'name': 'Midland', 'value': 2.673},
{'name': 'Montreal', 'value': 5.505},
{'name': 'Ottawa', 'value': 7.981},
{'name': 'Peshawar', 'value': 7.463},
{'name': 'Philadelphia', 'value': 0.0},
{'name': 'Porto', 'value': 4.636},
{'name': 'Quetta', 'value': -1.818},
{'name': 'Saidu Sharif', 'value': 1.449},
{'name': 'San Francisco', 'value': 1.663},
{'name': 'Shanghai', 'value': 0.474},
{'name': 'Shimla', 'value': 8.609},
{'name': 'Singapore', 'value': 0.0},
{'name': 'Sydney', 'value': 6.393},
{'name': 'Townsville', 'value': 2.424}
            ]
        }
    ]
};

if (option && typeof option === 'object') {
    myChart.setOption(option);
}

        </script>
    </body>
</html>
    