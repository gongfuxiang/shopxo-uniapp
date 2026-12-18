<template>
    <view v-if="rows.length > 0" class="layout-goods-list">
                                                            <view v-if="config.view_list_show_style == 'rolling'" class="module-goods-content">
                                                                <layout-rolling
                                                                    :fit-view="fitView"
                                                                    :item-width="layout_rolling_item_width(config)"
                                                                    :item-margin="layout_rolling_item_margin(config)"
                                                                    :autoplay="layout_rolling_is_auto_play(config)"
                                                                    :interval="layout_rolling_interval(config)"
                                                                    :show-dots="layout_rolling_is_nav_dot(config)"
                                                                    :roll="layout_rolling_value(config)"
                                                                    :nav-dot-ent="layout_frontend_cfg(config, 'nav_dot_ent', '')"
                                                                    :count="rows.length">
                                                                    <view
                                                                        v-for="(item, index2spg) in rows"
                                                                        :key="index2spg"
                                                                        :class="layout_module_item_class(config, 'layout-rolling-item')"
                                                                        :style="layout_fit_item_style(config)"
                                                                        @tap="layout_url_event"
                                                                        :data-value="item.goods_url || ''">
                                                                        <view class="goods-photo" :style="goods_photo_box_style()">
                                                                            <image :src="item.images" mode="aspectFill" class="goods-photo-img" :style="goods_photo_img_style()"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(config)"><view v-if="layout_item_info_bg_style(config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(config)"></view>
                                                                            <block v-if="layout_goods_is_price_top(config)">
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                    <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                    <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </layout-rolling>
                                                            </view>
                                                            <view v-else-if="config.view_list_show_style == 'leftright'" :class="'module-goods-content module-list-content is-leftright ' + layout_list_ent()" :style="layout_list_wrap_style()">
                                                                <view v-for="(item, index2stwzy) in rows" :key="index2stwzy" class="item" :style="layout_dmc_col_style(config)">
                                                                    <view :class="layout_module_item_class(config)" :style="layout_item_card_style(config, fitView ? 'display:flex;align-items:flex-start;width:auto;max-width:100%;overflow:hidden;box-sizing:border-box;' : '')" @tap="layout_url_event" :data-value="item.goods_url || ''">
                                                                        <view v-if="fitView" :style="layout_leftright_box(config)">
                                                                            <image :src="item.images" mode="aspectFill" style="width:100%;height:100%;display:block;"></image>
                                                                        </view>
                                                                        <view v-else class="fl">
                                                                            <view
                                                                            :class="frontend.media_fixed.media_container_ent"
                                                                            :style="frontend.media_fixed.media_container_style">
                                                                                <image :src="item.images" :mode="layout_media_image_mode(frontend.media_fixed)" :class="layout_media_image_class(frontend.media_fixed, 'image')" :style="layout_media_image_style(frontend.media_fixed)" class="image"></image>
                                                                            </view>
                                                                        </view>
                                                                        <view class="item-info" :class="fitView ? '' : 'fl'" :style="layout_item_info_style(config, fitView ? 'flex:1;min-width:0;margin-left:8px;' : (frontend.item_right_style || ''))"><view v-if="layout_item_info_bg_style(config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(config)"></view>
                                                                            <block v-if="layout_goods_is_price_top(config)">
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                    <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                    <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                            <view v-else :class="'module-goods-content module-list-content ' + layout_list_ent()" :style="layout_list_wrap_style()">
                                                                <view v-for="(item, index2spm) in rows" :key="index2spm" class="item" :style="layout_dmc_col_style(config)">
                                                                    <view :class="layout_module_item_class(config)" :style="layout_item_card_style(config)" @tap="layout_url_event" :data-value="item.goods_url || ''">
                                                                        <view class="goods-photo" :style="goods_photo_box_style()">
                                                                            <image :src="item.images" mode="aspectFill" class="goods-photo-img" :style="goods_photo_img_style()"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(config)"><view v-if="layout_item_info_bg_style(config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(config)"></view>
                                                                                <block v-if="layout_goods_is_price_top(config)">
                                                                                    <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                                </block>
                                                                                <block v-else>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(config)" :style="layout_goods_title_style(config)">{{item.title}}</view>
                                                                                    <view class="module-price-box" :style="layout_goods_price_align_style(config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(config, item)" class="module-price-original" :style="layout_goods_original_margin_style(config)"><text class="module-price-symbol" :style="layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                </block>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                            </view>
    </view>
</template>
<script>
    const app = getApp();
    import layoutRolling from '@/pages/design/components/layout/layout-rolling.vue';
    export default {
        components: {
            'layout-rolling': layoutRolling
        },
        data() {
            return {
                dmc_photo_side: 0
            };
        },
        mounted() {
            this.dmc_measure_list_photo();
        },
        updated() {
            this.dmc_measure_list_photo();
        },
        methods: {
            // 链接地址事件
            layout_url_event(e) {
                if (app && app.globalData && app.globalData.url_event) {
                    app.globalData.url_event(e);
                }
            },

            // 信息区是否上浮
            layout_item_info_float_enabled(config) {
                var fc = (config && config.frontend_config) || {};
                var on = fc.item_info_is_float != null ? fc.item_info_is_float : (config || {}).item_info_is_float;
                if (parseInt(on || 0, 10) !== 1) {
                    return false;
                }
                return String((config || {}).view_list_show_style || 'routine') !== 'leftright';
            },
            // 信息区上浮像素
            layout_item_info_float_px(config) {
                var fc = (config && config.frontend_config) || {};
                var n = parseInt(fc.item_info_float != null ? fc.item_info_float : (config || {}).item_info_float, 10);
                if (isNaN(n) || n < 0) {
                    n = 20;
                }
                if (n > 200) {
                    n = 200;
                }
                return n;
            },
            // 模块项 class
            layout_module_item_class(config, extra) {
                var cls = 'module-item';
                if (this.layout_item_info_float_enabled(config)) {
                    cls += ' is-info-float';
                }
                if (extra) {
                    cls += ' ' + extra;
                }
                return cls;
            },
            // 信息区样式
            layout_item_info_style(config, extra) {
                var style = String(extra || '') + this.layout_frontend_cfg(config, 'item_info_style', '');
                if (this.layout_item_info_float_enabled(config) && !/margin-top\s*:\s*-/i.test(style)) {
                    style += 'margin-top:-' + this.layout_item_info_float_px(config) + 'px;position:relative;z-index:2;';
                }
                var bg = String(this.layout_frontend_cfg(config, 'item_info_bg_image_style', '') || '');
                if (!bg) {
                    return style;
                }
                var img = bg.match(/background-image\s*:\s*url\(([^)]+)\)/i);
                if (img && /background-image\s*:/i.test(style)) {
                    style = style.replace(/background-image\s*:\s*([^;]+);/i, 'background-image:url(' + img[1] + '),$1;');
                    style += bg.replace(/background-image\s*:\s*url\([^)]+\)\s*;?/i, '');
                } else {
                    style += bg;
                }
                return style;
            },
            // 信息区背景样式
            layout_item_info_bg_style(config) {
                return '';
            },
            // 商品卡片：item_style + style_background_images（手机端去掉列表 gutter margin，间距改走容器 gap）
            layout_item_card_style(config, extra) {
                var style = String(extra || '') + String(this.layout_frontend_cfg(config, 'item_style', '') || '');
                var url = String((config || {}).style_background_images || '').trim();
                if (!url) {
                    return style;
                }
                var mode = (config || {}).style_background_images_style;
                var bg = this.layout_bg_image_css(url, mode == null || mode === '' ? '0' : mode);
                if (/background-image\s*:\s*url\(/i.test(style)) {
                    return style.replace(/background-image\s*:\s*url\(([^)]*)\)/i, 'background-image:url(' + url + ')');
                }
                if (/background-image\s*:/i.test(style)) {
                    style = style.replace(/background-image\s*:\s*/i, 'background-image:url(' + url + '),');
                    style += bg.replace(/background-image\s*:\s*url\([^)]+\)\s*;?/i, '');
                    return style;
                }
                return style + bg;
            },
            // 背景图 CSS
            layout_bg_image_css(url, mode) {
                var pos = 'background-repeat:no-repeat;background-position:top;background-size:100% auto;';
                switch (String(mode == null || mode === '' ? '0' : mode)) {
                    case '1':
                        pos = 'background-repeat:no-repeat;background-position:bottom;background-size:100% auto;';
                        break;
                    case '2':
                        pos = 'background-repeat:no-repeat;background-position:center;background-size:100% auto;';
                        break;
                    case '3':
                        pos = 'background-repeat:repeat;background-position:0 0;background-size:auto;';
                        break;
                    case '4':
                        pos = 'background-repeat:no-repeat;background-size:cover;background-position:center;';
                        break;
                }
                return pos + 'background-image:url(' + url + ');';
            },
            // 卡片外边距按真实四边保留；项间距走容器 gap（style_gap）
            layout_item_style_normalize(style) {
                return String(style || '').replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
            },
            // 前台配置字段
            layout_frontend_cfg(config, key, def) {
                config = config || {};
                var fc = config.frontend_config;
                if (fc == null || typeof fc !== 'object') {
                    return def;
                }
                var v = fc[key];
                if (v === undefined || v === null || v === '') {
                    return def;
                }
                if (key === 'item_style') {
                    return this.layout_item_style_normalize(v);
                }
                return v;
            },
            // 列表项间距：优先 style_gap；兼容旧外边距左/上、list_ent avg-N
            layout_list_item_gap(config) {
                config = config || {};
                if (config.style_gap !== undefined && config.style_gap !== null && String(config.style_gap) !== '') {
                    var g = parseInt(config.style_gap, 10);
                    return isNaN(g) ? 0 : Math.max(0, Math.min(100, g));
                }
                // 数据魔方商品前缀
                if (config.style_dmc_gitem_gap !== undefined && config.style_dmc_gitem_gap !== null && String(config.style_dmc_gitem_gap) !== '') {
                    var dg = parseInt(config.style_dmc_gitem_gap, 10);
                    return isNaN(dg) ? 0 : Math.max(0, Math.min(100, dg));
                }
                var sides = ['top', 'right', 'bottom', 'left'];
                var has_side = false;
                for (var i = 0; i < sides.length; i++) {
                    var raw = config['style_margin_' + sides[i]];
                    if (raw !== undefined && raw !== null && String(raw) !== '') {
                        has_side = true;
                        break;
                    }
                }
                if (has_side) {
                    var left = parseInt(config.style_margin_left, 10);
                    var top = parseInt(config.style_margin_top, 10);
                    var l = isNaN(left) ? 0 : Math.max(0, left);
                    var t = isNaN(top) ? 0 : Math.max(0, top);
                    return Math.max(l, t);
                }
                if (config.style_margin !== undefined && config.style_margin !== null && String(config.style_margin) !== '') {
                    var m = parseInt(config.style_margin, 10);
                    return isNaN(m) ? 0 : Math.max(0, m);
                }
                var fc = config.frontend_config;
                if (fc != null && typeof fc === 'object') {
                    var am = String(fc.list_ent || '').match(/module-list-content-avg-(\d+)/);
                    if (am) {
                        var ag = parseInt(am[1], 10);
                        return isNaN(ag) ? 0 : Math.max(0, ag);
                    }
                }
                return 0;
            },
            // 去掉 avg 负 margin（float 抵消在 grid 上无效）；无间距加 gapless
            layout_list_ent() {
                var ent = String((this.frontend && this.frontend.list_ent) || '')
                    .replace(/module-list-content-avg-\d+\s*/g, '')
                    .replace(/module-list-gapless\s*/g, '');
                if (this.layout_list_item_gap(this.config) <= 0) {
                    ent = 'module-list-gapless ' + ent;
                }
                return ent.replace(/\s+/g, ' ').trim();
            },
            // 数据魔方列数
            dmc_col_count(config) {
                var n = 0;
                var matched = String((this.frontend && this.frontend.list_ent) || '').match(/module-list-sm-(\d+)/);
                if (matched) {
                    n = parseInt(matched[1], 10);
                }
                if (!n) {
                    n = parseInt(this.layout_goods_cfg(config, 'view_list_number_sm', 0), 10);
                }
                if (!n || n < 1) {
                    n = this.fitView ? 1 : 2;
                }
                if (n > 12) {
                    n = 12;
                }
                return n;
            },
            // 与 layout.vue 一致：grid + gap，不再用 item margin-left 做间距（避免左侧空一截）
            layout_list_wrap_style() {
                var n = this.dmc_col_count(this.config);
                var gap = this.layout_list_item_gap(this.config);
                var style = 'display:grid;grid-template-columns:repeat(' + n + ',minmax(0,1fr));width:100%;box-sizing:border-box;align-items:start;';
                if (gap > 0) {
                    style += 'gap:' + gap + 'px;';
                }
                return style;
            },
            // 数据魔方列样式
            layout_dmc_col_style(config) {
                return 'min-width:0;width:auto;max-width:none;box-sizing:border-box;float:none;margin:0;padding:0;';
            },
            // 左图右文容器
            layout_leftright_box(config) {
                var style = String((this.frontend.media_fixed && this.frontend.media_fixed.media_container_style) || '');
                var width_match = style.match(/(?:^|;)\s*width\s*:\s*(\d+(?:\.\d+)?)px/i);
                var height_match = style.match(/(?:^|;)\s*height\s*:\s*(\d+(?:\.\d+)?)px/i);
                var w = width_match ? width_match[1] : 72;
                var h = height_match ? height_match[1] : w;
                var radius = '';
                var radius_match = style.match(/border-radius\s*:[^;]+/i);
                if (radius_match) {
                    radius = radius_match[0] + ';';
                }
                return 'width:' + w + 'px;height:' + h + 'px;flex:0 0 auto;max-width:46%;overflow:hidden;' + radius;
            },
            // 遍历数据魔方格子
            dmc_walk(node, className) {
                while (node) {
                    if (node.classList && node.classList.contains(className)) {
                        return node;
                    }
                    node = node.parentNode;
                }
                return null;
            },
            // 和网页一样：图高先用列宽，格子扣掉标题后更矮才缩小
            dmc_fit_photo_side() {
                var root = this.$el;
                if (!root || !root.querySelector) {
                    return 0;
                }
                var col = root.querySelector('.item');
                if (!col || !(col.clientWidth > 8)) {
                    return 0;
                }
                var side = Math.floor(col.clientWidth);
                var cell = this.dmc_walk(col, 'item-data-magic');
                var text = 0;
                var bottom = root.querySelector('.item-info');
                if (bottom && typeof window !== 'undefined' && window.getComputedStyle) {
                    var cs = window.getComputedStyle(bottom);
                    text = bottom.offsetHeight + (parseFloat(cs.marginTop) || 0) + (parseFloat(cs.marginBottom) || 0);
                }
                if (cell && cell.clientHeight > text + 48) {
                    var room = Math.floor(cell.clientHeight - text - 8);
                    if (room > 48 && room < side) {
                        side = room;
                    }
                }
                return side;
            },
            // 商品配置取值
            layout_goods_cfg(config, key, def) {
                config = config || {};
                var v = config[key];
                if (v === undefined || v === null || v === '') {
                    var fc = config.frontend_config;
                    if (fc != null && typeof fc === 'object') {
                        v = fc[key];
                    }
                }
                if (v === undefined || v === null || v === '') {
                    return def;
                }
                return v;
            },
            // 商品开关标记
            layout_goods_flag(config, key) {
                var v = this.layout_goods_cfg(config, key, 0);
                return v === true || v === 1 || v === '1';
            },
            // 媒体开关标记
            layout_media_flags(media_fixed) {
                var ent = String(((media_fixed || {}).media_ent) || '');
                var style = String(((media_fixed || {}).media_container_style) || '');
                return {
                    is_width: ent.indexOf('module-fixed-doc-ent-width') >= 0,
                    is_height: ent.indexOf('module-fixed-doc-ent-height') >= 0,
                    is_auto: ent.indexOf('module-fixed-doc-ent-auto') >= 0,
                    is_cover: ent.indexOf('module-fixed-doc-ent-cover') >= 0,
                    has_box: /(?:^|;)\s*(max-)?height\s*:\s*[0-9.]+(px|rpx|rem|em|vh)/.test(style)
                };
            },
            // 媒体图片 mode
            layout_media_image_mode(media_fixed) {
                var f = this.layout_media_flags(media_fixed);
                if ((f.is_cover || f.is_height) && f.has_box) {
                    return 'aspectFill';
                }
                return 'widthFix';
            },
            // 媒体图片样式
            layout_media_image_style(media_fixed) {
                media_fixed = media_fixed || {};
                var style = String(media_fixed.media_container_style || '');
                var f = this.layout_media_flags(media_fixed);
                if (!f.has_box) {
                    if ((f.is_width || f.is_cover || f.is_height) && style.indexOf('width:') === -1) {
                        style += 'width:100%;';
                    }
                    return style.replace(/(?:^|;)\s*height\s*:\s*100%\s*;?/g, ';').replace(/;;+/g, ';');
                }
                if (f.is_cover || f.is_height) {
                    if (style.indexOf('width:') === -1) {
                        style += 'width:100%;';
                    }
                    if (!/(?:^|;)\s*height\s*:/.test(style)) {
                        style += 'height:100%;';
                    }
                } else if (f.is_width && style.indexOf('width:') === -1) {
                    style += 'width:100%;';
                }
                return style;
            },
            // 媒体图片 class
            layout_media_image_class(media_fixed, extra) {
                media_fixed = media_fixed || {};
                var ent = String(media_fixed.media_ent || '');
                var f = this.layout_media_flags(media_fixed);
                if (!f.has_box) {
                    ent = ent.replace(/module-fixed-doc-ent-cover/g, '').replace(/module-fixed-doc-ent-height/g, '').replace(/\s+/g, ' ').trim();
                }
                return (ent + ' ' + (extra || '')).replace(/\s+/g, ' ').trim();
            },
            // 商品默认价格样式
            layout_goods_price_default(key) {
                var map = {
                    goods_price_font_size: 14,
                    goods_price_color: '#E22C08',
                    goods_price_symbol_font_size: 14,
                    goods_price_symbol_color: '#E22C08',
                    goods_original_price_font_size: 12,
                    goods_original_price_color: '#999999',
                    goods_original_price_symbol_font_size: 12,
                    goods_original_price_symbol_color: '#999999'
                };
                return Object.prototype.hasOwnProperty.call(map, key) ? map[key] : '';
            },
            // 商品文字样式
            layout_goods_text_style(config, size_key, color_key) {
                var size = parseInt(this.layout_goods_cfg(config, size_key, 0), 10);
                var color = String(this.layout_goods_cfg(config, color_key, '') || '').replace(/^\s+|\s+$/g, '');
                if (isNaN(size) || size <= 0) {
                    size = parseInt(this.layout_goods_price_default(size_key) || 0, 10);
                }
                if (!/^(#([0-9a-fA-F]{3,8})|(rgb|rgba|hsl|hsla)\([0-9.,%\s]+\))$/.test(color)) {
                    color = String(this.layout_goods_price_default(color_key) || '');
                }
                var style = '';
                if (!isNaN(size) && size > 0) {
                    if (size > 100) {
                        size = 100;
                    }
                    style += 'font-size:' + size + 'px;';
                }
                if (/^(#([0-9a-fA-F]{3,8})|(rgb|rgba|hsl|hsla)\([0-9.,%\s]+\))$/.test(color)) {
                    style += 'color:' + color + ';';
                }
                if (size_key === 'goods_price_font_size' && this.layout_goods_flag(config, 'goods_price_bold')) {
                    style += 'font-weight:700;';
                }
                if (String(size_key || '').indexOf('original_price') >= 0 || String(color_key || '').indexOf('original_price') >= 0) {
                    style += 'text-decoration:line-through;';
                }
                return style;
            },
            // 商品标题行数 class
            layout_goods_title_line_class(config) {
                var n = parseInt(this.layout_goods_cfg(config, 'goods_title_line', 2), 10);
                var cls = (n === 1) ? 'module-title-line-1' : 'module-title-line-2';
                var size = parseInt(this.layout_goods_cfg(config, 'goods_title_font_size', 0), 10);
                if (!isNaN(size) && size > 0) {
                    cls += ' module-title-custom-size';
                }
                return cls;
            },
            // 商品标题样式
            layout_goods_title_style(config) {
                var style = this.layout_goods_text_style(config, 'goods_title_font_size', 'goods_title_color');
                var align = this.layout_goods_cfg(config, 'goods_title_align', 'left');
                if (['left', 'center', 'right'].indexOf(align) < 0) {
                    align = 'left';
                }
                var n = parseInt(this.layout_goods_cfg(config, 'goods_title_line', 2), 10) === 1 ? 1 : 2;
                var size = parseInt(this.layout_goods_cfg(config, 'goods_title_font_size', 0), 10);
                var box = (!isNaN(size) && size > 0) ? ('height:' + (n * 1.4) + 'em;line-height:1.4;') : ('height:' + (n * 20) + 'px;line-height:20px;');
                if (this.layout_goods_flag(config, 'goods_title_bold')) {
                    style += 'font-weight:700;';
                }
                return style + 'text-align:' + align + ';' + box + 'overflow:hidden;display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:' + n + ';white-space:normal;word-break:break-all;';
            },
            // 价格是否置顶显示
            layout_goods_is_price_top(config) {
                return this.layout_goods_flag(config, 'goods_is_price_top');
            },
            // 商品价格对齐样式
            layout_goods_price_align_style(config) {
                var align = this.layout_goods_cfg(config, 'goods_price_align', 'left');
                if (['left', 'center', 'right'].indexOf(align) < 0) {
                    align = 'left';
                }
                return 'text-align:' + align + ';';
            },
            // 售价用最低价，没有最低价时用原来的价格
            layout_goods_sale_price(item) {
                item = item || {};
                if (item.min_price != null && item.min_price !== '') {
                    return item.min_price;
                }
                return item.price || '';
            },
            // 是否显示原价
            layout_goods_show_original(config, item) {
                if (!this.layout_goods_flag(config, 'goods_is_show_original_price')) {
                    return false;
                }
                var orig = (item || {}).original_price;
                return orig != null && orig !== '' && parseFloat(orig) > 0;
            },
            // 原价外边距样式
            layout_goods_original_margin_style(config) {
                var raw = this.layout_goods_cfg(config, 'goods_original_price_margin', '');
                var n = raw === '' || raw === undefined || raw === null ? 8 : parseInt(raw, 10);
                if (isNaN(n) || n < 0) {
                    n = 0;
                }
                if (n > 100) {
                    n = 100;
                }
                return 'margin-left:' + n + 'px;';
            },
            // 滚动配置值
            layout_rolling_value(config) {
                return ((config || {}).view_list_show_style_value_arr) || {};
            },
            // 滚动开关标记
            layout_rolling_flag(val) {
                return val === true || val === 1 || val === '1';
            },
            // 滚动是否自动播放
            layout_rolling_is_auto_play(config) {
                return this.layout_rolling_flag(this.layout_rolling_value(config).is_auto_play);
            },
            // 滚动间隔
            layout_rolling_interval(config) {
                var n = parseInt(this.layout_rolling_value(config).auto_play_interval || 3, 10);
                if (isNaN(n) || n < 1) {
                    n = 3;
                }
                if (n > 30) {
                    n = 30;
                }
                return n * 1000;
            },
            // 滚动是否显示导航点
            layout_rolling_is_nav_dot(config) {
                var fc = (config || {}).frontend_config || {};
                if (String(fc.nav_dot_ent || '').indexOf('slides-rolling-not-dot') >= 0) {
                    return false;
                }
                return this.layout_rolling_flag(this.layout_rolling_value(config).is_nav_dot);
            },
            // 滚动项宽度
            layout_rolling_item_width(config) {
                return parseInt(this.layout_rolling_value(config).item_width || 200, 10) || 200;
            },
            // 滚动项间距
            layout_rolling_item_margin(config) {
                var gap = this.layout_list_item_gap(config);
                if (gap > 0 || (config && (
                    (config.style_gap !== undefined && config.style_gap !== null && String(config.style_gap) !== '') ||
                    (config.style_dmc_gitem_gap !== undefined && config.style_dmc_gitem_gap !== null && String(config.style_dmc_gitem_gap) !== '')
                ))) {
                    return gap;
                }
                var m = this.layout_rolling_value(config).item_margin;
                if (m === undefined || m === null || m === '') {
                    return 10;
                }
                var n = parseInt(m, 10);
                return isNaN(n) ? 10 : n;
            },
            // 滚动项样式
            layout_rolling_item_style(config) {
                var w = this.layout_rolling_item_width(config);
                var m = this.layout_rolling_item_margin(config);
                return 'width:' + w + 'px;margin-right:' + m + 'px;flex-shrink:0;box-sizing:border-box;' + this.layout_item_card_style(config);
            },
            // 适配项样式
            layout_fit_item_style(config) {
                if (!this.fitView) {
                    return this.layout_rolling_item_style(config);
                }
                var m = this.layout_rolling_item_margin(config);
                return 'width:var(--dmc-roll-w) !important;max-width:100%;margin-right:' + m + 'px;flex-shrink:0;box-sizing:border-box;' + this.layout_item_card_style(config);
            },
            // 数据魔方圆角样式
            dmc_radius_style(style) {
                var m = String(style || '').match(/border-radius\s*:[^;]+/i);
                return m ? (m[0] + ';') : '';
            },
            // 测量数据魔方列表图
            dmc_measure_list_photo() {
                var show = (this.config || {}).view_list_show_style;
                if (this.fitView) {
                    if (show === 'leftright' || show === 'rolling') {
                        return;
                    }
                    var side = this.dmc_fit_photo_side();
                    if (side > 8 && side !== this.dmc_photo_side) {
                        this.dmc_photo_side = side;
                    }
                    return;
                }
                if (show === 'leftright') {
                    return;
                }
                var root = this.$el;
                if (!root || !root.querySelector) {
                    return;
                }
                var el = root.querySelector('.goods-photo') || root.querySelector('.module-item');
                var w = el ? Math.floor(el.clientWidth || 0) : 0;
                if (w > 8 && w !== this.dmc_photo_side) {
                    this.dmc_photo_side = w;
                }
            },
            // 商品图边长
            goods_photo_side() {
                var show = (this.config || {}).view_list_show_style;
                if (show === 'rolling') {
                    if (this.fitView) {
                        return 0;
                    }
                    var w = this.layout_rolling_item_width(this.config);
                    return w > 0 ? w : 200;
                }
                return this.dmc_photo_side > 8 ? this.dmc_photo_side : 0;
            },
            // 商品图容器样式
            goods_photo_box_style() {
                var radius = this.dmc_radius_style((this.frontend.media_fixed || {}).media_container_style);
                if (this.fitView && (this.config || {}).view_list_show_style === 'rolling') {
                    return radius + 'position:relative;display:block;width:100%;height:var(--dmc-roll-img-h) !important;max-height:var(--dmc-roll-img-h) !important;overflow:hidden;';
                }
                var h = this.goods_photo_side();
                if (h > 0) {
                    return radius + 'position:relative;display:block;width:100%;height:' + h + 'px !important;overflow:hidden;';
                }
                return radius + 'position:relative;display:block;width:100%;height:0;padding-top:100%;overflow:hidden;box-sizing:content-box;';
            },
            // 商品图样式
            goods_photo_img_style() {
                if (this.fitView && (this.config || {}).view_list_show_style === 'rolling') {
                    return 'display:block;width:100% !important;height:var(--dmc-roll-img-h) !important;max-height:var(--dmc-roll-img-h) !important;';
                }
                var h = this.goods_photo_side();
                if (h > 0) {
                    return 'display:block;width:100% !important;height:' + h + 'px !important;';
                }
                return 'position:absolute;left:0;top:0;display:block;width:100% !important;height:100% !important;';
            }
        },
        props: {
            config: {
                type: Object,
                default: function () { return {}; }
            },
            list: {
                type: [Array, Object],
                default: function () { return []; }
            },
            currencySymbol: {
                type: String,
                default: ''
            },
            imageFit: {
                type: String,
                default: ''
            },
            fitView: {
                type: Boolean,
                default: false
            }
        },
        computed: {
            rows() {
                var list = this.list;
                if (!list) {
                    return [];
                }
                if (Object.prototype.toString.call(list) === '[object Array]') {
                    return list;
                }
                var arr = [];
                for (var k in list) {
                    if (Object.prototype.hasOwnProperty.call(list, k) && list[k] && typeof list[k] === 'object') {
                        arr.push(list[k]);
                    }
                }
                return arr;
            },
            frontend() {
                var fc = (this.config && this.config.frontend_config) ? this.config.frontend_config : {};
                var media = fc.media_fixed;
                if (!media || typeof media !== 'object') {
                    media = {
                        media_container_ent: '',
                        media_container_style: '',
                        media_ent: ''
                    };
                } else {
                    media = Object.assign({}, media);
                }
                var right = String(fc.item_right_style || '');
                if (String((this.config || {}).view_list_show_style || '') === 'leftright') {
                    media.media_ent = String(media.media_ent || '')
                        .replace(/module-fixed-doc-ent-width\s*/g, '')
                        .replace(/\s+/g, ' ')
                        .trim();
                    var st = String(media.media_container_style || '');
                    if (!/(?:^|;)\s*width\s*:\s*[0-9.]+px/i.test(st)) {
                        st += (st && st.slice(-1) !== ';' ? ';' : '') + 'width:100px;';
                    }
                    if (!/(?:^|;)\s*height\s*:\s*[0-9.]+px/i.test(st) && !/--mf-h-(?:sm|md|lg)\s*:/.test(st)) {
                        st += (st && st.slice(-1) !== ';' ? ';' : '') + 'height:100px;';
                    }
                    media.media_container_style = st;
                    right = right.replace(/(?:^|;)\s*width\s*:\s*calc\([^;]+\)\s*;?/gi, ';')
                        .replace(/(?:^|;)\s*width\s*:\s*[^;]+;?/gi, ';');
                    if (!/margin-left\s*:/i.test(right)) {
                        right += 'margin-left:10px;';
                    }
                    right += 'min-width:0;';
                    right = right.replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
                }
                return {
                    list_ent: fc.list_ent || '',
                    item_style: fc.item_style || '',
                    item_right_style: right,
                    nav_dot_ent: fc.nav_dot_ent || '',
                    media_fixed: media
                };
            }
        }
    };
</script>
