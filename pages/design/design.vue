<template>
    <view :class="theme_view">
        <block v-if="(data || null) != null">
            <!-- 搜索：左右/上保留间距，底贴紧下方装修模块，避免与文章等模块之间多出一条白缝 -->
            <block v-if="parseInt(data.is_header || 0) == 1">
                <view class="bg-white design-header-search">
                    <component-search
                        :propIsEnterSearchStart="true"
                        :propIsBtn="true"
                        propSize="sm"
                        :propPlaceholder="$t('common.enter_product_name_search')"
                        propPlaceholderClass="cr-grey-c"
                        propIconColor="#999"
                        propBgColor="#f5f5f5"
                        propBrColor="#eee"
                    ></component-search>
                </view>
            </block>

            <!-- 拖拽模式、引入拖拽数据模块 -->
            <view class="layout-area-shell" :style="layout_area_padding_style">
                <view v-if="layout_area_bg_style" class="layout-bg-image-layer layout-area-bg-layer" :style="layout_area_bg_style"></view>
                <component-layout ref="layout_nav" :propData="layout_data"></component-layout>
            </view>

            <!-- 结尾 -->
            <block v-if="parseInt(data.is_footer || 0) == 1">
                <component-bottom-line :propStatus="data_bottom_line_status ? 1 : 0"></component-bottom-line>
            </block>
        </block>
        <block v-else>
            <component-no-data :propStatus="data_list_loding_status" :propMsg="data_list_loding_msg"></component-no-data>
        </block>

        <!-- 公共 -->
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentLayout from "@/pages/design/components/layout/layout";
    import componentSearch from "@/components/search/search";
    import componentNoData from "@/components/no-data/no-data";
    import componentBottomLine from "@/components/bottom-line/bottom-line";
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                data_bottom_line_status: false,
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                load_status: 0,
                params: null,
                data: null,
                layout_data: [],
                layout_common: null,
                layout_area_bg_style: '',
                layout_area_padding_style: '',
                // 自定义分享信息
                share_info: {}
            };
        },

        components: {
            componentCommon,
            componentLayout,
            componentSearch,
            componentNoData,
            componentBottomLine
        },

        onLoad(params) {
            // 参数处理
            params = app.globalData.launch_params_handle(params);

            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);

            // 设置参数
            this.setData({
                params: params,
            });
        },

        onShow() {
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();

            // 加载数据
            this.get_data();

            // 公共onshow事件
            this.init_common();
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
            // 初始化公共
            init_common() {
                // 公共onshow事件（$refs 未就绪时自动延后重试）
                app.globalData.page_common_on_show(this);
            },

            // 获取数据
            get_data(params = {}) {
                // 还没有数据则读取缓存
                var cache_key = app.globalData.data.cache_design_page_data_key+(this.params.id || 0);
                if (this.load_status == 0) {
                    // 本地缓存数据
                    var upd_data = uni.getStorageSync(cache_key) || null;
                    if (upd_data != null) {
                        // 先使用缓存数据展示
                        this.setData(upd_data);

                        // 已有本地缓存则直接取远程有效数据（默认首次取的是远程缓存数据）
                        params['is_cache'] = 0;

                        // 公共onshow事件
                        this.init_common();
                    }
                } else {
                    // 已有本地缓存则直接取远程有效数据（默认首次取的是远程缓存数据）
                    params['is_cache'] = 0;
                }
                uni.request({
                    url: app.globalData.get_request_url("index", "design"),
                    method: 'POST',
                    data: {...this.params, ...params},
                    dataType: 'json',
                    success: res => {
                        uni.stopPullDownRefresh();
                        if (res.data.code == 0) {
                            var data = res.data.data;
                            var common = data.layout_common || null;
                            var common_fc = (common && common.frontend_config) ? common.frontend_config : {};
                            // 色/图必须同一节点，否则渐变合并后 size/repeat 落空会变成平铺
                            var upd_data = {
                                data: (data.data || null) != null && data.data.length != 0 ? data.data : null,
                                layout_data: data.layout_data || [],
                                layout_common: common,
                                layout_area_bg_style: (common_fc.area_bg_color_style || '') + (common_fc.area_bg_image_style || ''),
                                layout_area_padding_style: common_fc.area_padding_style || '',
                                data_list_loding_msg: '',
                                data_list_loding_status: 0,
                                data_bottom_line_status: true
                            };
                            this.setData(upd_data);

                            // 存储缓存
                            uni.setStorageSync(cache_key, upd_data);

                            // 是否需要重新加载数据
                            if (parseInt(data.is_result_data_cache || 0) == 1) {
                                this.get_data({ is_cache: 0 });
                            }

                            if ((this.data || null) != null) {
                                // 基础自定义分享
                                this.setData({
                                    share_info: {
                                        title: this.data.seo_title || this.data.name,
                                        desc: this.data.seo_desc,
                                        path: '/pages/design/design',
                                        query: 'id='+this.data.id,
                                        img: this.data.share_images || this.data.logo
                                    }
                                });

                                // 标题名称
                                uni.setNavigationBarTitle({
                                    title: this.data.name
                                });

                                // 公共onshow事件
                                this.init_common();
                            }

                            // 分享菜单处理
                            app.globalData.page_share_handle(this.share_info);
                        } else {
                            this.setData({
                                data_bottom_line_status: false,
                                data_list_loding_status: 2,
                                data_list_loding_msg: res.data.msg
                            });
                        }

                        // 非首次状态
                        this.setData({
                            load_status: 1
                        });
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        this.setData({
                            data_bottom_line_status: false,
                            data_list_loding_status: 2,
                            load_status: 1,
                            data_list_loding_msg: this.$t('common.internet_error_tips')
                        });
                    }
                });
            }
        }
    };
</script>
<style scoped>
/* flex 列：拦住子级上下外边距，避免塌到设计区外壳外 */
.layout-area-shell{position:relative;isolation:isolate;z-index:0;display:flex;flex-direction:column;width:100%;box-sizing:border-box}
.layout-area-shell .layout-area-bg-layer{z-index:0}
.layout-bg-image-layer{position:absolute;left:0;right:0;top:0;bottom:0;width:100%;height:100%;box-sizing:border-box;background-color:transparent;pointer-events:none;z-index:-1;border-radius:inherit}
.design-header-search {
    padding: 24rpx 24rpx 0;
    box-sizing: border-box;
    position: relative;
    z-index: 1;
    /* 下压 1px 盖住与下方装修区交界的半像素缝 */
    margin-bottom: -1px;
}
</style>