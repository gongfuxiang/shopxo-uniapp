<template>
    <view :class="theme_view">
        <view v-if="(data || null) != null" class="pr">
            <!-- 头部 -->
            <block v-if="(data.is_header || 0) == 1">
                <component-shop-header :propBase="data_base" :propShop="shop" :propShopGoodsCategory="shop_goods_category" :propShopNavigation="shop_navigation" :propShopFavorUser="shop_favor_user"></component-shop-header>
            </block>

            <!-- 拖拽模式、引入拖拽数据模块 -->
            <component-layout ref="layout_nav" :propData="layout_data"></component-layout>

            <!-- 结尾 -->
            <block v-if="(data.is_footer || 0) == 1">
                <component-bottom-line :propStatus="data_bottom_line_status"></component-bottom-line>
            </block>
        </view>
        <block v-else>
            <!-- 提示信息 -->
            <component-no-data :propStatus="data_list_loding_status" :propMsg="data_list_loding_msg || ''"></component-no-data>
        </block>

        <!-- 公共 -->
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentLayout from "@/pages/design/components/layout/layout";
    import componentNoData from "@/components/no-data/no-data";
    import componentBottomLine from "@/components/bottom-line/bottom-line";
    import componentShopHeader from '@/pages/plugins/shop/components/shop-header/shop-header';
    import pluginLocale from '../locale/index.js';

    var common_static_url = app.globalData.get_static_url('common');
    export default {
        mixins: [pluginLocale],
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                data_bottom_line_status: false,
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                params: {},
                data_base: null,
                data: null,
                layout_data: [],
                shop: null,
                shop_favor_user: [],
                shop_navigation: [],
                shop_goods_category: [],
                // 自定义分享信息
                share_info: {}
            };
        },

        components: {
            componentCommon,
            componentLayout,
            componentNoData,
            componentBottomLine,
            componentShopHeader
        },

        onLoad(params) {
            // 参数处理
            params = app.globalData.launch_params_handle(params);

            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);

            // 设置参数
            this.setData({
                params: params
            });
        },

        onShow() {
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();

            // 加载数据
            this.get_data();

            // 公共onshow事件（$refs 未就绪时自动延后重试）
            app.globalData.page_common_on_show(this);
        },

        // 页面滚动时收起导航里已打开的二级和更多
        onPageScroll() {
            var layout = this.$refs.layout_nav;
            if (layout && layout.layout_nav_popup_close_all) {
                layout.layout_nav_popup_close_all();
            }
        },

        // 下拉刷新
        onPullDownRefresh() {
            this.get_data();
        },

        methods: {
            // 获取数据
            get_data() {
                uni.request({
                    url: app.globalData.get_request_url("index", "design", "shop"),
                    method: 'POST',
                    data: this.params,
                    dataType: 'json',
                    success: res => {
                        uni.stopPullDownRefresh();
                        if (res.data.code == 0) {
                            var data = res.data.data;
                            var base = data.base || null;
                            this.setData({
                                data_base: base,
                                shop: (data.shop || null) == null || data.shop.length <= 0 ? null : data.shop,
                                shop_favor_user: data.shop_favor_user || [],
                                shop_navigation: data.shop_navigation || [],
                                shop_goods_category: data.shop_goods_category || [],
                                data: (data.data || null) != null && data.data.length != 0 ? data.data : null,
                                layout_data: data.layout_data || [],
                                data_list_loding_msg: '',
                                data_list_loding_status: 0,
                                data_bottom_line_status: true
                            });

                            if ((this.data || null) != null) {
                                // 基础自定义分享
                                this.setData({
                                    share_info: {
                                        title: this.data.seo_title || this.data.name,
                                        desc: this.data.seo_desc,
                                        path: '/pages/plugins/shop/design/design',
                                        query: 'id='+this.data.id,
                                        img: this.data.share_images || this.data.logo
                                    }
                                });
                            }
                        } else {
                            this.setData({
                                data_bottom_line_status: false,
                                data_list_loding_status: 2,
                                data_list_loding_msg: res.data.msg || ''
                            });
                        }

                        // 分享菜单处理
                        app.globalData.page_share_handle(this.share_info);
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        this.setData({
                            data_bottom_line_status: false,
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips') || ''
                        });
                    }
                });
            }
        }
    };
</script>
<style>
</style>