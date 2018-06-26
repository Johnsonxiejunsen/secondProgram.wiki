
            $http({
                method: 'POST',
                url: 'lawMap/findLawMapInfo',
                data: {
                    dept_name: dept_name,
                    districtcode: districtCode,
                    org_type: org_type,
                    pagenum: pagenum,
                    pagesize: 6
                }
            }).success(function (datas) {
                $("#orgList").html("");
                var length = datas.length;
                if (length != 0) {
                    markers = [];
                    var str = "<ul>";
                    var maxLng = datas[0].lng;
                    var minLng = datas[0].lng;
                    var maxLat = datas[0].lat;
                    var minLat = datas[0].lat;
                    var res;
                    for (var i = 0; i < length; i++) {
                        var name = datas[i].name;
                        listpoints[i] = new BMap.Point(datas[i].lng, datas[i].lat);
                        if (datas[i].address == undefined) {
                            var address = "";
                        } else {
                            var address = datas[i].address;
                        }

                        if (name == '-1') {
                            name = '暂无';
                        }
                        if (address == '-1' || address == '') {
                            address = '暂无';
                        }
                        $('#orgList').html('');
                        str += '<li>';
                        str += "<div class='fl_ss_icon blue'>" + (i + 1) + "</div>";
                        str += " <div class='fl_ss_rig'>";
                        str += "<span class='fl_tit' style='color:#00F;text-decoration:none;cursor:pointer'>" + name + "</span>";
                        str += "<span class='fl_subtit' style='text-decoration:none;cursor:pointer'>" + address + "</span>";
                        str += "</div>";
                        str += '</li>';
                        //本地测试 注释此代码不然报错
                        $scope.inforwindow(datas[i], i);
                        //计算最大经纬度和最小经纬度
                        res = datas[i];
                        if (res.lng > maxLng) maxLng = res.lng;
                        if (res.lng < minLng) minLng = res.lng;
                        if (res.lat > maxLat) maxLat = res.lat;
                        if (res.lat < minLat) minLat = res.lat;
                    }
                    str += '</ul>';
                    $("#orgList").html(str);
                    //分页
                    if (pagenum == 1) {
                        $scope.turn_page(datas[0].num, dept_name, districtCode, uri, $scope.mapParams.org_type);
                    }
                    //自适应显示marker
                    var cenLng = (parseFloat(maxLng) + parseFloat(minLng)) / 2;
                    var cenLat = (parseFloat(maxLat) + parseFloat(minLat)) / 2;
                    var zoom = $scope.getZoom(maxLng, minLng, maxLat, minLat);
                    smallmap.centerAndZoom(new BMap.Point(cenLng, cenLat), zoom);
                    //给每个查询结果添加鼠标事件
                    var list = document.querySelectorAll("#orgList li");
                    for (var i = 0; i < list.length; i++) {
                        (function (j) {
                            //添加点击事件
                            list[j].onclick = function () {
                                $("#panel").html('');
                                $scope.closeResult();
                                smallmap.setCenter(listpoints[j]);
                                var myIcon = new BMap.Icon("http://webapi.amap.com/theme/v1.3/markers/n/mark_r" + (j + 1) + ".png", new BMap.Size(20, 32), {anchor: new BMap.Size(10, 30)});
                                markers[j].setIcon(myIcon);
                                markers[j].setTop(true);
                                inforwindows[j].open(markers[j]);
                            };
                            //添加鼠标悬浮事件
                            list[j].onmouseover = function () {
                                var myIcon = new BMap.Icon("http://webapi.amap.com/theme/v1.3/markers/n/mark_r" + (j + 1) + ".png", new BMap.Size(20, 32), {anchor: new BMap.Size(10, 30)});
                                markers[j].setIcon(myIcon);
                                markers[j].setTop(true);
                            };
                            //添加鼠标离开事件
                            list[j].onmouseout = function () {
                                var myIcon = new BMap.Icon("http://webapi.amap.com/theme/v1.3/markers/n/mark_b" + (j + 1) + ".png", new BMap.Size(20, 32), {anchor: new BMap.Size(10, 30)});
                                markers[j].setIcon(myIcon);
                                markers[j].setTop(false);
                            };
                        })(i);
                    }
                } else {
                    $("#page").html("");
                    $("#orgList").html("<ul><li><span><p style='margin-left:45px;'>没有找到您要搜索的机构</p></span></li></ul>");
                }
            }).error(function (res) {
                //params = res.item;
                //messager.showMessage("error","数据不存在！");
            });
        };