<script>
    const app = getApp();
    import layoutRolling from '@/pages/design/components/layout/layout-rolling.vue';
    import layoutGoodsList from '@/pages/design/components/layout/layout-goods-list.vue';
    import noticeMarquee from '@/pages/design/components/layout/notice-marquee.vue';
    // 显式注册：layout 常被其它分包异步引用，仅靠 easycom 时小程序偶发找不到 mp-html
    import mpHtml from '@/uni_modules/mp-html/components/mp-html/mp-html.vue';
    import componentPopup from '@/components/popup/popup.vue';
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                // 基础配置
                is_first: 1,
                currency_symbol: app.globalData.currency_symbol(),
                // 轮播基础配置（激活点用主题主色）
                indicator_color: 'rgba(0, 0, 0, .2)',
                indicator_active_color: app.globalData.get_theme_color() || '#1677ff',
                circular: true,
                goods_tabs_active: {},
                dmc_list_side: {},
                layout_search_keywords: {},
                layout_keywords_show: false,
                layout_keywords_list: [],
                layout_keywords_style: '',
                banner_pos: {},
                banner_clock: {},
                banner_leave: {},
                // 自定义画布实际渲染宽度（避免 H5 整窗 windowWidth 与窄画布不一致导致档位/高度错乱）
                layout_custom_view_width: 0,
                // 自定义滑动指示器当前页（key: a-b-c）
                custom_roll_pos: {}
            };
        },

        components: {
            'layout-rolling': layoutRolling,
            'layout-goods-list': layoutGoodsList,
            'notice-marquee': noticeMarquee,
            'mp-html': mpHtml,
            'component-popup': componentPopup
        },
        props: {
            propData: Array
        },
        watch: {
            // 有明确高度时补 class，替代小程序禁止的 [style*=...] 属性选择器
            propData: {
                immediate: true,
                handler(list) {
                    this.layout_enrich_media_fixed_height(list);
                    this.layout_custom_measure_width();
                }
            }
        },
        // 在组件实例进入页面节点树时执行
        beforeMount: function() {
            this.init_config();
        },
        mounted: function() {
            this.layout_dmc_measure_list_photos();
            this.layout_custom_measure_width();
            var self = this;
            this._banner_timer = setInterval(function () {
                self.layout_banner_tick();
            }, 500);
            // H5 改窗宽时重测画布，避免档位/高度仍按旧宽度
            // #ifdef H5
            this._layout_custom_on_resize = function () {
                self.layout_custom_measure_width();
            };
            if (typeof window !== 'undefined' && window.addEventListener) {
                window.addEventListener('resize', this._layout_custom_on_resize);
            }
            // #endif
        },
        beforeDestroy: function() {
            if (this._banner_timer) {
                clearInterval(this._banner_timer);
            }
            var leave_timer = this._banner_leave_timer || {};
            var leave_key;
            for (leave_key in leave_timer) {
                if (Object.prototype.hasOwnProperty.call(leave_timer, leave_key)) {
                    clearTimeout(leave_timer[leave_key]);
                }
            }
            // #ifdef H5
            if (this._layout_custom_on_resize && typeof window !== 'undefined' && window.removeEventListener) {
                window.removeEventListener('resize', this._layout_custom_on_resize);
            }
            // #endif
        },
        updated: function() {
            this.layout_dmc_measure_list_photos();
            this.layout_custom_measure_width();
        },
        // 页面被展示
        onPageShow: function() {
            this.init_config();
            
            // 非首次进入则重新初始化配置接口
            if (this.is_first == 0) {
                app.globalData.init_config();
            }

            this.setData({
                is_first: 0
            });
        },
        methods: {
            // 初始化配置
            init_config(status) {
                if ((status || false) == true) {
                    this.setData({
                        currency_symbol: app.globalData.get_config('currency_symbol') || app.globalData.data.currency_symbol,
                        indicator_active_color: app.globalData.get_theme_color() || '#1677ff'
                    });
                } else {
                    app.globalData.is_config(this, 'init_config');
                }
            },

            // 链接地址事件
            layout_url_event(e) {
                app.globalData.url_event(e);
            },

            // 优惠券主题编号
            layout_coupon_theme(config) {
                var theme = parseInt((config && config.coupon_theme) || 1, 10);
                return (theme >= 1 && theme <= 7) ? theme : 1;
            },

            // 优惠券列表
            layout_coupon_list(config) {
                var list = config && config.coupon_list;
                return (list && list.length) ? list : [];
            },

            // 优惠券空数据提示
            layout_coupon_empty(config) {
                return (config && config.coupon_empty_tips) || '';
            },

            // 优惠券主色
            layout_coupon_color(item) {
                return (item && item.bg_color_value) || '#D2364C';
            },

            // 优惠券是否不可用
            layout_coupon_off(item) {
                var status = parseInt((item && item.status_type) || 0, 10);
                return status === 2 || status === 4 || status === 5;
            },

            // 竖排文字所需高度
            layout_coupon_upright_height(size, text) {
                var chars = Array.from(String(text || '').trim());
                if (!chars.length) {
                    return Math.ceil(size * 1.6);
                }
                var upright = /[\u3400-\u9FFF\uF900-\uFAFF\u3040-\u30FF\uAC00-\uD7AF\u3000-\u303F\uFF00-\uFFEF]/;
                var h = 0;
                var latin = 0;
                var i;
                for (i = 0; i < chars.length; i++) {
                    if (upright.test(chars[i])) {
                        if (latin > 0) {
                            h += Math.ceil(size * 0.7 * latin);
                            latin = 0;
                        }
                        h += Math.ceil(size * 1.6);
                    } else {
                        latin += 1;
                    }
                }
                if (latin > 0) {
                    h += Math.ceil(size * 0.7 * latin);
                }
                return h;
            },

            // 优惠券项自适应高度样式
            layout_coupon_item_fit_style(config, item) {
                var theme = this.layout_coupon_theme(config);
                if (theme !== 5 && theme !== 7) {
                    return '';
                }
                var size = this.layout_coupon_css_size((config || {}).coupon_btn_font_size) || 12;
                var h = this.layout_coupon_upright_height(size, (item && item.status_operable_name) || '');
                var min = theme === 7 ? 64 : 68;
                return h > min ? ('min-height:' + h + 'px;') : '';
            },

            // 优惠券间距数值
            layout_coupon_gap_number(config) {
                var n = parseInt((config || {}).coupon_gap, 10);
                if (isNaN(n) || n < 0) {
                    n = 10;
                }
                if (n > 100) {
                    n = 100;
                }
                return n;
            },

            // scroll-view 里的 flex gap 不生效，间距加在后一张券上
            layout_coupon_item_gap_style(config, index, column) {
                if (!index) {
                    return '';
                }
                var n = this.layout_coupon_gap_number(config);
                if (n <= 0) {
                    return '';
                }
                return column ? ('margin-top:' + n + 'px;') : ('margin-left:' + n + 'px;');
            },

            // 优惠券轨道样式
            layout_coupon_track_style(config) {
                return this.layout_coupon_padding_style(config, 'style_coupon_track_');
            },

            // 优惠券内边距样式
            layout_coupon_padding_style(config, prefix) {
                var sides = ['top', 'right', 'bottom', 'left'];
                var vals = [];
                var any = false;
                for (var i = 0; i < sides.length; i++) {
                    var raw = (config || {})[prefix + 'padding_' + sides[i]];
                    if (raw !== undefined && raw !== null && String(raw) !== '') {
                        any = true;
                    }
                    var n = parseInt(raw, 10);
                    vals.push((!isNaN(n) && n > 0 && n <= 100) ? n : 0);
                }
                return any ? ('padding:' + vals.join('px ') + 'px;') : '';
            },

            // 优惠券展示 class
            layout_coupon_show_class(config) {
                if (this.layout_coupon_theme(config) !== 3 || String((config || {}).coupon_layout_type || 'list') !== 'scroll') {
                    return '';
                }
                return ' is-scroll';
            },

            // 优惠券面额区宽度
            layout_coupon_price_width_style(config) {
                var theme = this.layout_coupon_theme(config);
                if ([3].indexOf(theme) < 0) {
                    return '';
                }
                var n = parseInt((config || {}).coupon_price_width, 10);
                if (isNaN(n) || n < 1) {
                    return '';
                }
                if (n > 400) {
                    n = 400;
                }
                return 'width:' + n + 'px;text-align:center;';
            },

            // 优惠券圆弧样式
            layout_coupon_arc_style(config, item) {
                var bg = this.layout_coupon_layer_style(config, 'style_coupon_card_', 'coupon_card_bg');
                if (!bg) {
                    bg = 'background-color:' + this.layout_coupon_color(item) + ';';
                }
                return bg;
            },

            // 优惠券分割线样式
            layout_coupon_split_style(config, item, edge) {
                config = config || {};
                edge = edge === 'left' ? 'left' : 'right';
                var style = String(config.coupon_split_style || 'dashed');
                if (['solid', 'dashed', 'dotted', 'double', 'none'].indexOf(style) < 0) {
                    style = 'dashed';
                }
                if (style === 'none') {
                    return 'border-' + edge + '-width:0;border-' + edge + '-style:none;';
                }
                var width = config.coupon_split_width === '' || config.coupon_split_width == null ? 1 : parseInt(config.coupon_split_width, 10);
                if (isNaN(width) || width < 0) {
                    width = 1;
                }
                if (width > 20) {
                    width = 20;
                }
                if (width === 0) {
                    return 'border-' + edge + '-width:0;border-' + edge + '-style:none;';
                }
                var color = this.layout_coupon_css_color(config.coupon_split_color) || (edge === 'left' ? '#fff' : this.layout_coupon_price_color(config, item));
                return 'border-' + edge + '-width:' + width + 'px;border-' + edge + '-style:' + style + ';border-' + edge + '-color:' + color + ';';
            },

            // 优惠券主体样式
            layout_coupon_main_style(config) {
                return this.layout_coupon_layer_style(config, 'style_coupon_main_', '');
            },

            // 优惠券按钮圆弧样式
            layout_coupon_btn_arc_style(config, item) {
                var bg = this.layout_coupon_layer_style(config, 'style_coupon_btn_', 'coupon_btn_bg');
                return bg || this.layout_coupon_arc_style(config, item);
            },

            // 优惠券卡片宽度
            layout_coupon_card_width_style(config) {
                var theme = this.layout_coupon_theme(config);
                if ([1, 2, 3, 4, 5, 6, 7].indexOf(theme) < 0) {
                    return '';
                }
                if (theme === 3 && String((config || {}).coupon_layout_type || 'list') !== 'scroll') {
                    return '';
                }
                var n = parseInt((config || {}).coupon_card_width, 10);
                if (isNaN(n) || n < 1) {
                    return '';
                }
                if (n > 600) {
                    n = 600;
                }
                return 'width:' + n + 'px;';
            },

            // 优惠券外壳样式
            layout_coupon_shell_style(config, item) {
                var theme = this.layout_coupon_theme(config);
                var face = this.layout_coupon_face_css(config);
                var width = this.layout_coupon_card_width_style(config);
                var pad = theme === 7 ? '' : this.layout_coupon_padding_style(config, 'style_coupon_card_');
                var fit = this.layout_coupon_item_fit_style(config, item);
                if (theme === 2) {
                    return face + width + pad;
                }
                if (theme === 5) {
                    return this.layout_coupon_radius_style(config) + this.layout_coupon_border_css(config, 'style_coupon_card_') + width + fit + pad;
                }
                var bg = this.layout_coupon_layer_style(config, 'style_coupon_card_', 'coupon_card_bg');
                if (!bg) {
                    bg = 'background-color:' + this.layout_coupon_color(item) + ';';
                }
                return bg + this.layout_coupon_radius_style(config) + this.layout_coupon_border_css(config, 'style_coupon_card_') + width + pad + (theme === 7 ? fit : '');
            },

            // 优惠券外壳颜色
            layout_coupon_shell_color(config, item) {
                var value = this.layout_coupon_background_value(config, 'style_coupon_card_', 'coupon_card_bg');
                if (value && String(value).indexOf('gradient') < 0) {
                    return value;
                }
                return this.layout_coupon_color(item);
            },

            // 优惠券面额颜色
            layout_coupon_price_color(config, item) {
                return this.layout_coupon_css_color((config || {}).coupon_price_color) || this.layout_coupon_color(item);
            },

            // 优惠券圆角样式
            layout_coupon_radius_style(config) {
                return this.layout_coupon_radius_css(config, 'style_coupon_card_', 'coupon_card_radius');
            },

            // 优惠券票面 CSS
            layout_coupon_face_css(config) {
                return this.layout_coupon_layer_style(config, 'style_coupon_card_', 'coupon_card_bg') + this.layout_coupon_radius_style(config) + this.layout_coupon_border_css(config, 'style_coupon_card_');
            },

            // 优惠券背景值
            layout_coupon_background_value(config, prefix, legacy) {
                config = config || {};
                var color = String(config[prefix + 'background_color'] || '').trim();
                if (!color || (color.indexOf('gradient') >= 0 && !/#[0-9a-fA-F]{3,8}/.test(color))) {
                    color = this.layout_coupon_css_color(legacy ? config[legacy] : '');
                }
                return color;
            },

            // 优惠券背景 CSS
            layout_coupon_background_css(value) {
                if (!value) {
                    return '';
                }
                return (String(value).indexOf('gradient') >= 0 ? 'background:' : 'background-color:') + value + ';';
            },

            // 优惠券背景图 CSS
            layout_coupon_image_css(config, prefix) {
                config = config || {};
                var image = String(config[prefix + 'background_images'] || '').trim();
                if (!image) {
                    return '';
                }
                return this.layout_coupon_bg_image_css(image, config[prefix + 'background_images_style'] == null || config[prefix + 'background_images_style'] === '' ? '0' : config[prefix + 'background_images_style']);
            },

            // 优惠券色+图叠层样式
            layout_coupon_stack_style(color, imageCss) {
                if (!imageCss) {
                    return this.layout_coupon_background_css(color);
                }
                if (!color) {
                    return imageCss;
                }
                if (String(color).indexOf('gradient') >= 0) {
                    return String(imageCss).replace(/background-image:url\((.+)\);$/, 'background-image:url($1),' + color + ';');
                }
                return this.layout_coupon_background_css(color) + imageCss;
            },

            // 优惠券图层样式
            layout_coupon_layer_style(config, prefix, legacy) {
                return this.layout_coupon_stack_style(this.layout_coupon_background_value(config, prefix, legacy || ''), this.layout_coupon_image_css(config, prefix));
            },

            // 优惠券圆角 CSS
            layout_coupon_radius_css(config, prefix, legacy) {
                config = config || {};
                var sides = ['top_left', 'top_right', 'bottom_right', 'bottom_left'];
                var vals = [];
                var any = false;
                for (var i = 0; i < sides.length; i++) {
                    var raw = config[prefix + 'border_radius_' + sides[i]];
                    if (raw !== undefined && raw !== null && raw !== '') {
                        any = true;
                    }
                    var n = parseInt(raw, 10);
                    vals.push((!isNaN(n) && n > 0 && n <= 1000) ? n : 0);
                }
                if (any && vals[0] + vals[1] + vals[2] + vals[3] > 0) {
                    return 'border-radius:' + vals.join('px ') + 'px;';
                }
                var one = parseInt(config[prefix + 'border_radius'], 10);
                if (isNaN(one) || one < 1) {
                    one = legacy ? parseInt(config[legacy], 10) : 0;
                }
                if (isNaN(one) || one < 1) {
                    return '';
                }
                return 'border-radius:' + (one > 1000 ? 1000 : one) + 'px;';
            },

            // 优惠券边框 CSS
            layout_coupon_border_css(config, prefix) {
                config = config || {};
                var width = this.layout_coupon_css_size(config[prefix + 'border_width']);
                if (!width) {
                    return '';
                }
                var style = String(config[prefix + 'border_style'] || 'solid');
                if (['solid', 'dashed', 'dotted', 'double'].indexOf(style) < 0) {
                    style = 'solid';
                }
                var css = 'border-style:' + style + ';border-width:' + width + 'px;';
                var color = this.layout_coupon_css_color(config[prefix + 'border_color']);
                if (color) {
                    css += 'border-color:' + color + ';';
                }
                return css;
            },

            // 优惠券外层包裹样式
            layout_coupon_wrap_style(config) {
                if (this.layout_coupon_theme(config) === 2) {
                    return this.layout_coupon_theme2_shell_style(config);
                }
                return '';
            },

            // 优惠券主题2外壳样式
            layout_coupon_theme2_shell_style(config) {
                config = config || {};
                var image = String(config.style_background_images || config.style_coupon_shell_background_images || '').trim();
                var color = String(config.style_coupon_shell_background_color || '').trim();
                if (color.indexOf('gradient') >= 0 && !/#[0-9a-fA-F]{3,8}/.test(color)) {
                    color = '';
                }
                var css = '';
                if (image) {
                    var mode = String((config.style_background_images ? config.style_background_images_style : config.style_coupon_shell_background_images_style) || '4');
                    if (mode === '1') {
                        css += 'background-repeat:no-repeat;background-position:bottom;background-size:100% auto;';
                    } else if (mode === '2') {
                        css += 'background-repeat:no-repeat;background-position:center;background-size:100% auto;';
                    } else if (mode === '3') {
                        css += 'background-repeat:repeat;background-position:0 0;background-size:auto;';
                    } else if (mode === '0') {
                        css += 'background-repeat:no-repeat;background-position:top;background-size:100% auto;';
                    } else {
                        css += 'background-repeat:no-repeat;background-size:cover;background-position:center;';
                    }
                    css += 'background-image:url(' + image + ');';
                } else if (color) {
                    css += (color.indexOf('gradient') >= 0 ? 'background-image:' : 'background-color:') + color + ';';
                }
                return css + this.layout_coupon_radius_css(config, 'style_coupon_shell_', 'coupon_shell_radius');
            },

            // 优惠券领取区样式
            layout_coupon_claim_style(config) {
                return this.layout_coupon_layer_style(config, 'style_coupon_claim_', '') || 'background-color:#E23D3C;';
            },

            // 优惠券颜色值校验
            layout_coupon_css_color(value) {
                value = String(value || '').trim();
                if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(value)) {
                    return value;
                }
                if (/^rgba?\(\s*\d{1,3}\s*,\s*\d{1,3}\s*,\s*\d{1,3}\s*(,\s*(0|1|0?\.\d+)\s*)?\)$/.test(value)) {
                    return value;
                }
                return '';
            },

            // 优惠券尺寸数值
            layout_coupon_css_size(value) {
                var n = parseInt(value, 10);
                if (isNaN(n) || n < 1) {
                    return 0;
                }
                return n > 100 ? 100 : n;
            },

            // 优惠券分区样式
            layout_coupon_part_style(config, prefix, fallback) {
                config = config || {};
                var css = '';
                var size = this.layout_coupon_css_size(config[prefix + '_font_size']);
                if (size) {
                    css += 'font-size:' + size + 'px;';
                }
                var color = this.layout_coupon_css_color(config[prefix + '_color']);
                if (color) {
                    css += 'color:' + color + ';';
                } else if (fallback) {
                    css += 'color:' + fallback + ';';
                }
                if (parseInt(config[prefix + '_bold'] || 0, 10) === 1) {
                    css += 'font-weight:700;';
                }
                return css;
            },

            // 优惠券按钮样式
            layout_coupon_btn_style(config, fallbackColor, fallbackBg, off, withBox) {
                var css = this.layout_coupon_part_style(config, 'coupon_btn', fallbackColor);
                var theme = this.layout_coupon_theme(config);
                if (theme !== 5 && theme !== 7 && this.layout_coupon_css_size((config || {}).coupon_btn_font_size)) {
                    css += 'line-height:1.6;';
                }
                if (withBox !== false) {
                    css += this.layout_coupon_padding_style(config, 'style_coupon_btn_');
                }
                var bg = this.layout_coupon_layer_style(config, 'style_coupon_btn_', 'coupon_btn_bg');
                if (bg) {
                    css += bg;
                } else if (fallbackBg) {
                    css += 'background:' + fallbackBg + ';';
                }
                if (withBox === false) {
                    return css;
                }
                css += this.layout_coupon_radius_css(config, 'style_coupon_btn_', 'coupon_btn_radius');
                css += this.layout_coupon_border_css(config, 'style_coupon_btn_');
                return css;
            },

            // 优惠券票面样式
            layout_coupon_face_style(config, key) {
                config = config || {};
                var faceColor = this.layout_coupon_background_value(config, 'style_coupon_face_', '');
                if (Object.prototype.hasOwnProperty.call(config, 'style_coupon_face_background_images')) {
                    var custom = String(config.style_coupon_face_background_images || '').trim();
                    if (!custom || custom === 'none') {
                        return this.layout_coupon_background_css(faceColor);
                    }
                    return this.layout_coupon_stack_style(faceColor, this.layout_coupon_bg_image_css(custom, config.style_coupon_face_background_images_style));
                }
                var img = config.coupon_theme_img || {};
                var url = img[key] || '';
                return this.layout_coupon_stack_style(faceColor, url ? this.layout_coupon_bg_image_css(url, '4') : '');
            },

            // 优惠券背景图 CSS
            layout_coupon_bg_image_css(url, mode) {
                var pos = 'background-repeat:no-repeat;background-position:top;background-size:100% auto;';
                switch (String(mode == null || mode === '' ? '4' : mode)) {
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

            // 标题对齐
            layout_title_align(config) {
                var align = (config && config.title_align) || 'left';
                return (align === 'center' || align === 'right') ? align : 'left';
            },

            // 标题图标尺寸
            layout_title_icon_size(config) {
                var style = ((config && config.frontend_config) || {}).style_title_main || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                return matched ? (matched[1] + 'px') : '32rpx';
            },

            // 标题「更多」图标：未配置默认箭头；空字符串表示已清除
            layout_title_more_icon(config) {
                config = config || {};
                if (!Object.prototype.hasOwnProperty.call(config, 'title_more_icon')) {
                    return 'angle-right';
                }
                return String(config.title_more_icon || '').replace(/^icon-/, '');
            },
            // 标题更多图标尺寸
            layout_title_more_icon_size(config) {
                var style = ((config && config.frontend_config) || {}).style_title_more || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                return matched ? (matched[1] + 'px') : '24rpx';
            },
            // 标题更多图标颜色
            layout_title_more_icon_color(config) {
                var style = ((config && config.frontend_config) || {}).style_title_more || '';
                var matched = String(style).match(/color:\s*([^;]+)/i);
                return matched ? matched[1].trim() : '';
            },

            // 标题图片样式
            layout_title_image_style(config) {
                var style = ((config && config.frontend_config) || {}).style_title_main || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                var height = matched ? (matched[1] + 'px') : '32rpx';
                return 'height:' + height + ';width:auto;max-width:100%;';
            },

            // 公告图标尺寸
            layout_notice_icon_size(config) {
                var style = ((config && config.frontend_config) || {}).style_title || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                return matched ? (matched[1] + 'px') : '36rpx';
            },

            // 公告图片样式
            layout_notice_image_style(config) {
                var style = ((config && config.frontend_config) || {}).style_title || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                var height = matched ? (matched[1] + 'px') : '36rpx';
                return 'height:' + height + ';width:auto;max-width:100%;display:inline-block;vertical-align:middle;';
            },

            // 公告列表样式
            layout_notice_list_style(config) {
                var fc = (config && config.frontend_config) || {};
                if (fc.style_notice_list !== undefined && fc.style_notice_list !== null) {
                    return fc.style_notice_list;
                }
                return fc.style_news || '';
            },

            // 公告轮播样式
            layout_notice_swiper_style(config) {
                var style = this.layout_notice_list_style(config) || '';
                var matched = String(style).match(/font-size:\s*(\d+)px/);
                var height = matched ? (Math.ceil(Number(matched[1]) * 1.8) + 'px') : '56rpx';
                return 'height:' + height + ';' + style;
            },

            // 热词图标
            layout_keywords_icon(config) {
                var icon = (config && config.keywords_icon) ? config.keywords_icon : 'more-o';
                return 'icon-' + String(icon).replace(/^icon-/, '');
            },

            // 热词图标样式
            layout_keywords_icon_style(config) {
                return ((config && config.frontend_config) || {}).style_keywords_icon || '';
            },

            // 热词图标尺寸
            layout_keywords_icon_size(config) {
                var matched = String(this.layout_keywords_icon_style(config)).match(/font-size:\s*(\d+)px/);
                return matched ? (matched[1] + 'px') : '36rpx';
            },

            // 热词图标颜色
            layout_keywords_icon_color(config) {
                var matched = String(this.layout_keywords_icon_style(config)).match(/(?:^|;)color:\s*([^;]+)/);
                return matched ? matched[1] : '#666';
            },

            // 热词文本样式
            layout_keywords_text_style(config, wd) {
                var style = ((config && config.frontend_config) || {}).style_keywords || '';
                if (wd && wd.color) {
                    style += 'color:' + wd.color + ';';
                }
                return style;
            },

            // 打开热词列表
            layout_keywords_open_list(list, style) {
                this.setData({
                    layout_keywords_list: list || [],
                    layout_keywords_style: style || '',
                    layout_keywords_show: true
                });
            },

            // 关闭热词
            layout_keywords_close() {
                this.setData({
                    layout_keywords_show: false
                });
            },

            // 热词项样式
            layout_keywords_item_style(wd) {
                var style = this.layout_keywords_style || '';
                if (wd && wd.color) {
                    style += 'color:' + wd.color + ';';
                }
                return style;
            },

            // 点击热词跳转
            layout_keywords_go(e) {
                this.layout_keywords_show = false;
                this.layout_url_event(e);
            },

            // 搜索 frontend_config
            layout_search_fc(config) {
                return (config && config.frontend_config) || {};
            },

            // 搜索显示图标
            layout_search_show_icon(config) {
                var icon = config ? config.content_icon : null;
                if (icon == null) {
                    return true;
                }
                return String(icon) !== '';
            },

            // 搜索图标名称
            layout_search_icon_name(config) {
                var icon = (config && config.content_icon != null && String(config.content_icon) !== '') ? config.content_icon : 'search';
                return 'icon-' + String(icon).replace(/^icon-/, '');
            },

            // 搜索样式颜色
            layout_search_style_color(style) {
                var matched = String(style || '').match(/(?:^|;)\s*color\s*:\s*([^;]+)/);
                return matched ? matched[1].replace(/^\s+|\s+$/g, '') : '';
            },

            // 搜索图标颜色
            layout_search_icon_color(config) {
                return this.layout_search_style_color(this.layout_search_fc(config).icon_style);
            },

            // 搜索占位文案
            layout_search_placeholder(config) {
                if (config && config.content_placeholder != null) {
                    return config.content_placeholder;
                }
                return '请输入搜索关键词';
            },

            // 搜索条样式
            layout_search_bar_style(config) {
                return this.layout_search_fc(config).search_bar_style || '';
            },

            // 搜索按钮样式
            layout_search_btn_style(config) {
                return this.layout_search_fc(config).search_btn_style || '';
            },

            // 搜索输入框样式
            layout_search_input_style(config) {
                var color = this.layout_search_style_color(this.layout_search_bar_style(config)) || '#999999';
                return 'color:' + color + ';';
            },

            // 搜索按钮类型
            layout_search_btn_kind(config) {
                config = config || {};
                var type = config.content_button_type || 'text';
                if (type === 'image' && config.content_button_images) {
                    return 'image';
                }
                if (type === 'icon' && config.content_button_icon) {
                    return 'icon';
                }
                if (type !== 'image' && type !== 'icon' && (config.content_button_text == null || String(config.content_button_text) !== '')) {
                    return 'text';
                }
                return '';
            },

            // 搜索按钮文本
            layout_search_btn_text(config) {
                if (config && config.content_button_text != null && String(config.content_button_text) !== '') {
                    return config.content_button_text;
                }
                return '搜索';
            },

            // 搜索按钮图标
            layout_search_btn_icon(config) {
                return 'icon-' + String((config && config.content_button_icon) || '').replace(/^icon-/, '');
            },

            // 搜索按钮颜色
            layout_search_btn_color(config) {
                return this.layout_search_style_color(this.layout_search_btn_style(config)) || '#ffffff';
            },

            // 搜索输入事件
            layout_search_input(e) {
                var key = (e.currentTarget.dataset || {}).key || '';
                this.$set(this.layout_search_keywords, key, (e.detail && e.detail.value) || '');
            },

            // 搜索提交
            layout_search_submit(e) {
                var key = (e.currentTarget.dataset || {}).key || '';
                var typed = (e.detail && e.detail.value != null) ? e.detail.value : (this.layout_search_keywords[key] || '');
                var value = String(typed || '').replace(/^\s+|\s+$/g, '');
                var dataset = e.currentTarget.dataset || {};
                var search_app = dataset.searchApp || dataset.searchapp || '';
                if (search_app) {
                    var join = search_app.indexOf('?') >= 0 ? '&' : '?';
                    app.globalData.url_open(search_app + (value ? (join + 'keywords=' + encodeURIComponent(value)) : ''));
                    return;
                }
                app.globalData.url_open('/pages/goods-search/goods-search?keywords=' + encodeURIComponent(value));
            },

            // 搜索移动端唤起
            layout_search_mobile_start(config) {
                if (config && config.content_search_app) {
                    return false;
                }
                return parseInt((config && config.content_mobile_search_start) || 0, 10) === 1;
            },

            // 搜索开始
            layout_search_start() {
                app.globalData.url_open('/pages/goods-search-start/goods-search-start');
            },

            // 媒体容器有数值高度时加 is-fixed-height，供 class 选择器使用（避开小程序属性选择器限制）
            layout_enrich_media_fixed_height(list) {
                if (!list || !list.length) {
                    return;
                }
                for (var i = 0; i < list.length; i++) {
                    var children = (list[i] && list[i].children) || [];
                    for (var j = 0; j < children.length; j++) {
                        var modules = (children[j] && children[j].children) || [];
                        for (var k = 0; k < modules.length; k++) {
                            var cfg = modules[k] && modules[k].config;
                            var mf = cfg && cfg.frontend_config && cfg.frontend_config.media_fixed;
                            if (!mf || typeof mf !== 'object') {
                                continue;
                            }
                            var ent = String(mf.media_container_ent || '');
                            var raw_style = String(mf.media_container_style || '');
                            if (raw_style.indexOf('--mf-h-') >= 0 && ent.indexOf('has-screen-h') < 0) {
                                ent = (ent + ' has-screen-h').replace(/\s+/g, ' ').trim();
                                mf.media_container_ent = ent;
                            }
                            if (!this.layout_media_flags(mf).has_box) {
                                continue;
                            }
                            if (ent.indexOf('is-fixed-height') < 0) {
                                mf.media_container_ent = (ent + ' is-fixed-height').replace(/\s+/g, ' ').trim();
                            }
                        }
                    }
                }
            },

            // 解析媒体开关：宽100% / 高100% / 居中 / 铺满
            layout_media_flags(media_fixed) {
                var ent = String(((media_fixed || {}).media_ent) || '');
                var style = String(((media_fixed || {}).media_container_style) || '');
                return {
                    is_width: ent.indexOf('module-fixed-doc-ent-width') >= 0,
                    is_height: ent.indexOf('module-fixed-doc-ent-height') >= 0,
                    is_auto: ent.indexOf('module-fixed-doc-ent-auto') >= 0,
                    is_cover: ent.indexOf('module-fixed-doc-ent-cover') >= 0,
                    // 只有写了 height/max-height 数值才算有盒高度；单纯 height:100% 不算。分屏高度变量也算
                    has_box: /(?:^|;)\s*(max-)?height\s*:\s*[0-9.]+(px|rpx|rem|em|vh)/.test(style) || /--mf-h-(?:sm|md|lg)\s*:\s*[0-9.]/.test(style)
                };
            },

            // 媒体图片 mode
            // 铺满/高度100% 只有在容器有明确高度时才能用 aspectFill；否则用 widthFix，避免 height:100% 塌成 0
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
                // 分屏高度在容器上，图片跟容器走
                if (/--mf-h-(?:sm|md|lg)\s*:/.test(style)) {
                    style = style.replace(/(?:^|;)\s*height\s*:[^;]*/gi, '').replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
                    if (style && style.slice(-1) !== ';') {
                        style += ';';
                    }
                    if (style.indexOf('width:') === -1) {
                        style += 'width:100%;';
                    }
                    return style + 'height:100%;';
                }

                // 无盒高度时：绝不写 height:100%，只保证能看见
                if (!f.has_box) {
                    if ((f.is_width || f.is_cover || f.is_height) && style.indexOf('width:') === -1) {
                        style += 'width:100%;';
                    }
                    // 去掉样式里可能残留的百分比高度，防止塌陷
                    style = style.replace(/(?:^|;)\s*height\s*:\s*100%\s*;?/g, ';').replace(/;;+/g, ';');
                    return style;
                }

                // 有盒高度：铺满/高度100% 时宽高拉满，配合 aspectFill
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

            // 媒体图片 class：无盒高度时去掉会强制 height:100% 的 cover/height class
            layout_media_image_class(media_fixed, extra) {
                media_fixed = media_fixed || {};
                var ent = String(media_fixed.media_ent || '');
                var f = this.layout_media_flags(media_fixed);
                if (!f.has_box) {
                    ent = ent
                        .replace(/module-fixed-doc-ent-cover/g, '')
                        .replace(/module-fixed-doc-ent-height/g, '')
                        .replace(/\s+/g, ' ')
                        .trim();
                }
                return (ent + ' ' + (extra || '')).replace(/\s+/g, ' ').trim();
            },

            // 视频样式：无明确高度时不能 height:100%/auto（小程序原生 video 会塌成 0）
            layout_media_video_style(media_fixed) {
                media_fixed = media_fixed || {};
                var style = this.layout_media_image_style(media_fixed);
                var f = this.layout_media_flags(media_fixed);
                if (style.indexOf('width:') === -1) {
                    style += 'width:100%;';
                }
                if (f.has_box) {
                    if ((f.is_cover || f.is_height) && !/(?:^|;)\s*height\s*:/.test(style)) {
                        style += 'height:100%;';
                    }
                    return style;
                }
                // 无盒：给 16:9 默认高度，保证看得见；铺满/高100% 在此高度内生效
                if (!/(?:^|;)\s*height\s*:/.test(style) && !/(?:^|;)\s*max-height\s*:/.test(style)) {
                    style += 'height:422rpx;';
                }
                return style;
            },

            // 媒体视频 object-fit
            layout_media_video_object_fit(media_fixed) {
                var f = this.layout_media_flags(media_fixed);
                if (f.is_cover) {
                    return 'cover';
                }
                return 'contain';
            },

            // frontend_config 字段（小程序模板不能写 || {}，统一走方法）
            layout_frontend_cfg(config, key, def) {
                config = config || {};
                var fc = config.frontend_config;
                if (fc == null || typeof fc !== 'object') {
                    if (key === 'list_ent') {
                        return this.layout_list_ent_normalize(config, def || '');
                    }
                    return def;
                }
                var v = fc[key];
                if (v === undefined || v === null || v === '') {
                    if (key === 'list_ent') {
                        return this.layout_list_ent_normalize(config, def || '');
                    }
                    return def;
                }
                if (key === 'list_ent') {
                    return this.layout_list_ent_normalize(config, v);
                }
                if (key === 'item_style') {
                    return this.layout_style_strip_incomplete_border(this.layout_item_style_normalize(config, v));
                }
                if (['style', 'item_info_style', 'button_style', 'item_right_style', 'title_style', 'desc_style'].indexOf(key) >= 0) {
                    return this.layout_style_strip_incomplete_border(v);
                }
                return v;
            },

            // 单图/多图叠加文案
            layout_images_overlay_pos(config) {
                var pos = this.layout_frontend_cfg(config, 'overlay_position', '') || (config && config.style_overlay_position) || 'bottom';
                var legacy = {
                    tl: 'top', tc: 'top', tr: 'top',
                    ml: 'middle', mr: 'middle',
                    bl: 'bottom', bc: 'bottom', br: 'bottom'
                };
                if (legacy[pos]) {
                    pos = legacy[pos];
                }
                if (['top', 'middle', 'bottom'].indexOf(pos) === -1) {
                    pos = 'bottom';
                }
                return pos;
            },
            // 图片叠加是否有
            layout_images_overlay_has(config) {
                config = config || {};
                return (config.content_title || '') !== '' || (config.content_desc || '') !== '' || (config.content_button || '') !== '';
            },
            // 图片叠加项是否有
            layout_images_overlay_item_has(item) {
                item = item || {};
                return (item.title || '') !== '' || (item.desc || '') !== '' || (item.button || '') !== '';
            },

            // 列表项间距：优先 style_gap；兼容滚动 item_margin、旧外边距、list_ent avg-N；未配置为 0
            layout_list_item_gap(config) {
                config = config || {};
                if (config.style_gap !== undefined && config.style_gap !== null && String(config.style_gap) !== '') {
                    var g = parseInt(config.style_gap, 10);
                    return isNaN(g) ? 0 : Math.max(0, Math.min(100, g));
                }
                var rv = this.layout_rolling_value(config);
                if (rv && rv.item_margin !== undefined && rv.item_margin !== null && String(rv.item_margin) !== '') {
                    var im = parseInt(rv.item_margin, 10);
                    if (!isNaN(im)) {
                        return Math.max(0, Math.min(100, im));
                    }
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
                // 后台 FormBack 会把间距写进 frontend_config.list_ent 的 avg-N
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

            // 手机端列表用 grid gap，不再挂 avg-N（float 抵消在 grid 上无效）；无间距仍加 gapless 盖缝
            layout_list_ent_normalize(config, list_ent) {
                var ent = String(list_ent || '')
                    .replace(/module-list-content-avg-\d+\s*/g, '')
                    .replace(/module-list-gapless\s*/g, '');
                if (this.layout_list_item_gap(config) <= 0) {
                    ent = 'module-list-gapless ' + ent;
                }
                return ent.replace(/\s+/g, ' ').trim();
            },

            // 卡片外边距按真实四边保留；项间距已改走容器 gap（style_gap）
            layout_item_style_normalize(config, style) {
                return String(style || '').replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
            },

            // 有间距：只用 grid gap 做项间距（四周留白由内容样式配置，不在此加 padding）；无间距：容器铺卡片同色底盖缝
            layout_list_content_style(config) {
                var gap = this.layout_list_item_gap(config);
                if (gap > 0) {
                    return 'gap:' + gap + 'px;box-sizing:border-box;';
                }
                var style = String(this.layout_frontend_cfg(config, 'item_style', '') || '');
                var m = style.match(/background-color\s*:\s*([^;]+)/i);
                var bg = m ? String(m[1]).trim() : '#ffffff';
                if (!bg || bg === 'transparent' || bg === 'rgba(0, 0, 0, 0)') {
                    bg = '#ffffff';
                }
                return 'background-color:' + bg + ';';
            },

            // 仅有 border-style、无有效粗细时去掉边线声明（手机端会落到 medium 默认边框）
            layout_style_strip_incomplete_border(style) {
                style = String(style || '');
                if (!style) {
                    return '';
                }
                var m = style.match(/border-width\s*:\s*([^;]+)/i);
                var width_ok = false;
                if (m) {
                    var parts = String(m[1] || '').trim().split(/\s+/);
                    for (var i = 0; i < parts.length; i++) {
                        if (parseFloat(parts[i]) > 0) {
                            width_ok = true;
                            break;
                        }
                    }
                }
                if (width_ok) {
                    return style;
                }
                style = style.replace(/border-(?:top-|right-|bottom-|left-)?(?:style|color|width)\s*:[^;]+;?/gi, '');
                style = style.replace(/border\s*:[^;]+;?/gi, '');
                return style;
            },
            // 信息区上浮：仅上下/常规/滚动；左图右文无效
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
            // 信息区样式：色/边距 + 背景图（小程序 absolute+负z-index 不可靠，图直接叠到同一节点，在背景色之上）
            layout_item_info_style(config, extra) {
                var style = this.layout_leftright_info_extra(config, extra) + this.layout_frontend_cfg(config, 'item_info_style', '');
                if (this.layout_item_info_float_enabled(config) && !/margin-top\s*:\s*-/i.test(style)) {
                    style += 'margin-top:-' + this.layout_item_info_float_px(config) + 'px;position:relative;z-index:2;';
                }
                var bg = String(this.layout_frontend_cfg(config, 'item_info_bg_image_style', '') || '');
                if (!bg) {
                    return this.layout_style_strip_incomplete_border(style);
                }
                var img = bg.match(/background-image\s*:\s*url\(([^)]+)\)/i);
                if (img && /background-image\s*:/i.test(style)) {
                    style = style.replace(/background-image\s*:\s*([^;]+);/i, 'background-image:url(' + img[1] + '),$1;');
                    style += bg.replace(/background-image\s*:\s*url\([^)]+\)\s*;?/i, '');
                } else {
                    style += bg;
                }
                return this.layout_style_strip_incomplete_border(style);
            },
            // 已合并进 item-info，不再单独图层
            layout_item_info_bg_style(config) {
                return '';
            },
            // 商品/文章卡片样式：item_style + style_background_images（校正绝对路径或旧数据未 bake）
            layout_item_card_style(config, extra) {
                var style = String(extra || '') + String(this.layout_frontend_cfg(config, 'item_style', '') || '');
                var url = String((config || {}).style_background_images || '').trim();
                if (!url) {
                    return this.layout_style_strip_incomplete_border(style);
                }
                var mode = (config || {}).style_background_images_style;
                var bg = this.layout_coupon_bg_image_css(url, mode == null || mode === '' ? '0' : mode);
                if (/background-image\s*:\s*url\(/i.test(style)) {
                    return this.layout_style_strip_incomplete_border(style.replace(/background-image\s*:\s*url\(([^)]*)\)/i, 'background-image:url(' + url + ')'));
                }
                if (/background-image\s*:/i.test(style)) {
                    style = style.replace(/background-image\s*:\s*/i, 'background-image:url(' + url + '),');
                    style += bg.replace(/background-image\s*:\s*url\([^)]+\)\s*;?/i, '');
                    return this.layout_style_strip_incomplete_border(style);
                }
                return this.layout_style_strip_incomplete_border(style + bg);
            },
            // 已保存的图片宽高、铺满配置（左图右文去掉 width:100%，避免图占满一行）
            layout_media_fixed(config) {
                var mf = this.layout_frontend_cfg(config, 'media_fixed', null);
                mf = (mf != null && typeof mf === 'object') ? Object.assign({}, mf) : {};
                if (String((config || {}).view_list_show_style || '') === 'leftright') {
                    mf.media_ent = String(mf.media_ent || '')
                        .replace(/module-fixed-doc-ent-width\s*/g, '')
                        .replace(/\s+/g, ' ')
                        .trim();
                    var st = String(mf.media_container_style || '');
                    // 没有像素宽时补默认，避免弹性布局里被撑满
                    if (!/(?:^|;)\s*width\s*:\s*[0-9.]+px/i.test(st)) {
                        st += (st && st.slice(-1) !== ';' ? ';' : '') + 'width:100px;';
                    }
                    if (!/(?:^|;)\s*height\s*:\s*[0-9.]+px/i.test(st) && !/--mf-h-(?:sm|md|lg)\s*:/.test(st)) {
                        st += (st && st.slice(-1) !== ';' ? ';' : '') + 'height:100px;';
                    }
                    mf.media_container_style = st;
                }
                return mf;
            },
            // 图片配置里的单个字段
            layout_media_fixed_cfg(config, key, def) {
                var mf = this.layout_media_fixed(config);
                var v = mf[key];
                if (v === undefined || v === null || v === '') {
                    return def;
                }
                return v;
            },
            // 左图右文右侧文案：去掉旧的 calc 宽度，交给 flex
            layout_leftright_info_extra(config, extra) {
                var style = String(extra || '');
                if (String((config || {}).view_list_show_style || '') === 'leftright') {
                    style = style.replace(/(?:^|;)\s*width\s*:\s*calc\([^;]+\)\s*;?/gi, ';');
                    style = style.replace(/(?:^|;)\s*width\s*:\s*[^;]+;?/gi, ';');
                    if (!/margin-left\s*:/i.test(style)) {
                        style += 'margin-left:10px;';
                    }
                    style += 'min-width:0;';
                }
                return style.replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
            },
            // 商品配置取值（兼容 config / frontend_config）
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
            // 商品开关是否打开
            layout_goods_flag(config, key) {
                var v = this.layout_goods_cfg(config, key, 0);
                return v === true || v === 1 || v === '1';
            },
            // 商品标题行数 class（默认 2 行）
            layout_goods_title_line_class(config) {
                var n = parseInt(this.layout_goods_cfg(config, 'goods_title_line', 2), 10);
                var cls = (n === 1) ? 'module-title-line-1' : 'module-title-line-2';
                var size = parseInt(this.layout_goods_cfg(config, 'goods_title_font_size', 0), 10);
                if (!isNaN(size) && size > 0) {
                    cls += ' module-title-custom-size';
                }
                return cls;
            },
            // 选项卡数据
            layout_goods_tabs(config) {
                return this.layout_list_array(config && config.tabs);
            },
            // 单个选项卡名称加粗
            layout_goods_tab_name_style(tab) {
                return this.layout_goods_flag(tab, 'name_bold') ? 'font-weight:700;' : '';
            },
            // 选项卡风格，不认识的值按线条
            layout_goods_tabs_style(config, prefix) {
                prefix = prefix || 'goods_tabs';
                var style = (config && config[prefix + '_style']) || 'line';
                if (['line', 'button', 'card', 'segment'].indexOf(style) < 0) {
                    style = 'line';
                }
                return style;
            },
            // 选项卡颜色是否合法
            layout_goods_tabs_color_ok(color) {
                return /^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(color) || /^(rgb|rgba|hsl|hsla)\([0-9a-zA-Z\s.,%/]+\)$/.test(color);
            },
            // 选项卡背景：单色或指定方向的渐变
            layout_goods_tabs_background_ok(value) {
                if (this.layout_goods_tabs_color_ok(value)) {
                    return true;
                }
                var text = String(value || '');
                if (!/^linear-gradient\((90deg|180deg|45deg|315deg),/.test(text) || text.charAt(text.length - 1) !== ')') {
                    return false;
                }
                return !(/[;{}]|url\(|expression\(|javascript:/i.test(text) || text.length > 800);
            },
            // 选项卡颜色、圆角、内边距收成样式变量
            layout_goods_tabs_vars(config, prefix) {
                config = config || {};
                prefix = prefix || 'goods_tabs';
                var tab_style = String(this.layout_goods_cfg(config, prefix + '_style', 'line') || 'line');
                if (['line', 'button', 'card', 'segment'].indexOf(tab_style) === -1) {
                    tab_style = 'line';
                }
                var map = [
                    [prefix + '_color', '--goods-tabs-color'],
                    [prefix + '_active_color', '--goods-tabs-active']
                ];
                if (tab_style === 'card') {
                    map.push([prefix + '_border', '--goods-tabs-border']);
                }
                if (tab_style === 'line') {
                    map.push([prefix + '_decor', '--goods-tabs-decor']);
                    map.push([prefix + '_decor_active', '--goods-tabs-decor-active']);
                }
                var style = '';
                var track = String(this.layout_goods_cfg(config, prefix + '_track_background_color', '') || this.layout_goods_cfg(config, prefix + '_track_bg', '') || '');
                if (this.layout_goods_tabs_background_ok(track)) {
                    style += '--goods-tabs-track-bg:' + track + ';';
                }
                var item_bg = String(this.layout_goods_cfg(config, prefix + '_bg_background_color', '') || this.layout_goods_cfg(config, prefix + '_bg', '') || '');
                if (this.layout_goods_tabs_background_ok(item_bg)) {
                    style += '--goods-tabs-bg:' + item_bg + ';';
                }
                var item_bg_active = String(this.layout_goods_cfg(config, prefix + '_bg_active_background_color', '') || this.layout_goods_cfg(config, prefix + '_bg_active', '') || '');
                if (this.layout_goods_tabs_background_ok(item_bg_active)) {
                    style += '--goods-tabs-bg-active:' + item_bg_active + ';';
                }
                for (var i = 0; i < map.length; i++) {
                    var color = String(this.layout_goods_cfg(config, map[i][0], '') || '');
                    if (this.layout_goods_tabs_color_ok(color)) {
                        style += map[i][1] + ':' + color + ';';
                    }
                }
                var radius = this.layout_goods_tabs_radius_value(config, prefix + '_radius', tab_style === 'card');
                if (radius) {
                    style += '--goods-tabs-radius:' + radius + ';';
                }
                var bar_radius = this.layout_goods_tabs_radius_value(config, prefix + '_bar_radius', false);
                if (bar_radius) {
                    style += '--goods-tabs-bar-radius:' + bar_radius + ';';
                }
                var bar_pad = this.layout_goods_tabs_pad_value(config, prefix + '_pad_');
                if (bar_pad) {
                    style += '--goods-tabs-bar-pad:' + bar_pad + ';';
                }
                var item_pad = this.layout_goods_tabs_pad_value(config, prefix + '_data_pad_');
                if (item_pad) {
                    style += '--goods-tabs-item-pad:' + item_pad + ';';
                }
                var gap_raw = this.layout_goods_cfg(config, prefix + '_gap', '');
                if (tab_style !== 'segment' && gap_raw !== '' && gap_raw !== null && gap_raw !== undefined) {
                    var gap = parseInt(gap_raw, 10);
                    if (!isNaN(gap)) {
                        gap = Math.max(0, Math.min(100, gap));
                        style += '--goods-tabs-gap:' + gap + 'px;';
                    }
                }
                var font_size = parseInt(this.layout_goods_cfg(config, prefix + '_font_size', ''), 10);
                if (font_size > 0) {
                    style += '--goods-tabs-font-size:' + Math.min(font_size, 100) + 'px;';
                }
                if (tab_style === 'card') {
                    var border_style = String(this.layout_goods_cfg(config, prefix + '_border_style', '') || '');
                    if (['solid', 'dashed', 'dotted', 'double'].indexOf(border_style) !== -1) {
                        style += '--goods-tabs-border-style:' + border_style + ';';
                    }
                    var border_width_raw = this.layout_goods_cfg(config, prefix + '_border_width', '');
                    if (border_width_raw !== '' && border_width_raw !== null && border_width_raw !== undefined) {
                        var border_width = parseInt(border_width_raw, 10);
                        if (isNaN(border_width) || border_width < 0) {
                            border_width = 0;
                        }
                        style += '--goods-tabs-border-width:' + Math.min(border_width, 100) + 'px;';
                    } else if (this.layout_goods_tabs_color_ok(String(this.layout_goods_cfg(config, prefix + '_border', '') || ''))) {
                        style += '--goods-tabs-border-width:1px;';
                    }
                }
                return style;
            },
            // 选项卡圆角，四角优先，兼容以前的一个值
            layout_goods_tabs_radius_value(config, prefix, card_top) {
                config = config || {};
                var corners = ['top_left', 'top_right', 'bottom_right', 'bottom_left'];
                var has = false;
                var vals = [];
                for (var i = 0; i < corners.length; i++) {
                    var raw = this.layout_goods_cfg(config, prefix + '_' + corners[i], '');
                    var set = raw !== '' && raw !== null && raw !== undefined;
                    if (set) {
                        has = true;
                    }
                    var n = set ? parseInt(raw, 10) : 0;
                    if (isNaN(n) || n < 0) {
                        n = 0;
                    }
                    if (n > 1000) {
                        n = 1000;
                    }
                    vals.push(n + 'px');
                }
                if (has) {
                    return vals.join(' ');
                }
                var legacy_raw = this.layout_goods_cfg(config, prefix, '');
                if (legacy_raw === '' || legacy_raw === null || legacy_raw === undefined) {
                    return '';
                }
                var legacy = parseInt(legacy_raw, 10);
                if (isNaN(legacy)) {
                    return '';
                }
                legacy = Math.max(0, Math.min(1000, legacy));
                if (card_top) {
                    return legacy + 'px ' + legacy + 'px 0 0';
                }
                return legacy + 'px';
            },
            // 选项卡四边内边距
            layout_goods_tabs_pad_value(config, prefix) {
                config = config || {};
                var sides = ['top', 'right', 'bottom', 'left'];
                var has = false;
                var vals = [];
                for (var i = 0; i < sides.length; i++) {
                    var raw = this.layout_goods_cfg(config, prefix + sides[i], '');
                    if (raw !== '' && raw !== null && raw !== undefined) {
                        has = true;
                    }
                    var n = parseInt(raw, 10);
                    if (isNaN(n) || n < 0) {
                        n = 0;
                    }
                    if (n > 100) {
                        n = 100;
                    }
                    vals.push(n + 'px');
                }
                return has ? vals.join(' ') : '';
            },
            // 这一组选项卡在页面上的唯一键
            layout_goods_tabs_key(a, b, c) {
                return String(a) + '-' + String(b) + '-' + String(c);
            },
            // 这一项是不是当前选中的选项卡
            layout_goods_tabs_on(a, b, c, ti) {
                var key = this.layout_goods_tabs_key(a, b, c);
                var cur = this.goods_tabs_active[key];
                if (cur === undefined || cur === null) {
                    cur = 0;
                }
                return cur == ti;
            },
            // 当前选中选项卡里的商品或文章
            layout_goods_tab_list(config, a, b, c) {
                var tabs = this.layout_goods_tabs(config);
                var key = this.layout_goods_tabs_key(a, b, c);
                var cur = this.goods_tabs_active[key];
                if (cur === undefined || cur === null) {
                    cur = 0;
                }
                var tab = tabs[cur] || tabs[0] || {};
                return this.layout_list_array(tab.data_list);
            },
            // 列表有时是对象，统一转成数组
            layout_list_array(list) {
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
            // 选项卡项的滚动定位
            layout_goods_tabs_item_id(a, b, c, ti) {
                return 'lgt-' + a + '-' + b + '-' + c + '-' + ti;
            },
            // 当前选中项要滚到的位置
            layout_goods_tabs_into(a, b, c) {
                var key = this.layout_goods_tabs_key(a, b, c);
                var cur = this.goods_tabs_active[key];
                if (cur === undefined || cur === null) {
                    cur = 0;
                }
                return this.layout_goods_tabs_item_id(a, b, c, cur);
            },
            // 点击选项卡，记下当前项
            layout_goods_tabs_switch(e) {
                var key = e.currentTarget.dataset.key;
                var index = parseInt(e.currentTarget.dataset.index, 10) || 0;
                this.$set(this.goods_tabs_active, key, index);
            },
            // 商品文字样式（字号、颜色；未设置则留空）
            // 售价、原价没配置时的默认字号和颜色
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
            // 商品文字的字号和颜色，原价带中划线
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
            // 商品标题的字号、颜色、对齐和行高
            layout_goods_title_style(config) {
                var size = parseInt(this.layout_goods_cfg(config, 'goods_title_font_size', 0), 10);
                var color = String(this.layout_goods_cfg(config, 'goods_title_color', '') || '').replace(/^\s+|\s+$/g, '');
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
                var align = this.layout_goods_cfg(config, 'goods_title_align', 'left');
                if (['left', 'center', 'right'].indexOf(align) < 0) {
                    align = 'left';
                }
                style += 'text-align:' + align + ';';
                if (this.layout_goods_flag(config, 'goods_title_bold')) {
                    style += 'font-weight:700;';
                }
                var n = parseInt(this.layout_goods_cfg(config, 'goods_title_line', 2), 10) === 1 ? 1 : 2;
                var box = (!isNaN(size) && size > 0) ? ('height:' + (n * 1.4) + 'em;line-height:1.4;') : ('height:' + (n * 20) + 'px;line-height:20px;');
                style += box + 'overflow:hidden;display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:' + n + ';white-space:normal;word-break:break-all;';
                return style;
            },
            // 价格在标题上方
            layout_goods_is_price_top(config) {
                return this.layout_goods_flag(config, 'goods_is_price_top');
            },
            // 价格对齐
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
            // 显示原价（有有效原价才展示）
            layout_goods_show_original(config, item) {
                if (!this.layout_goods_flag(config, 'goods_is_show_original_price')) {
                    return false;
                }
                var orig = (item || {}).original_price;
                return orig != null && orig !== '' && parseFloat(orig) > 0;
            },
            // 原价和售价的间距，没填时是 8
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

            // 滚动模式配置（对齐 PC is_auto_play / is_nav_dot / item_width）
            // 滚动模式已保存的配置
            layout_banner_nav(config) {
                var nav = (config && config.carousel_nav_style) || 'dot';
                if (['none', 'dot', 'number', 'line', 'progress'].indexOf(nav) < 0) {
                    nav = 'dot';
                }
                return nav;
            },
            // 轮播切换动效
            layout_banner_motion(config) {
                var motion = (config && config.carousel_motion) || 'slide';
                if (['slide', 'fade', 'flip', 'zoom', 'rise', 'cover', 'cube', 'card'].indexOf(motion) < 0) {
                    motion = 'slide';
                }
                return motion;
            },
            // 轮播动效方向
            layout_banner_motion_dir(config) {
                var dir = (config && config.carousel_motion_dir) || 'rtl';
                if (['ltr', 'rtl', 'ttb', 'btt'].indexOf(dir) < 0) {
                    dir = 'rtl';
                }
                return dir;
            },
            // 轮播是否纵向滑动
            layout_banner_slide_vertical(config) {
                var dir = this.layout_banner_motion_dir(config);
                return dir === 'ttb' || dir === 'btt';
            },
            // 组件只能往后翻。左往右、上往下把整组翻面，循环仍按顺序走，末尾不会改方向
            layout_banner_slide_mirror(config) {
                var dir = this.layout_banner_motion_dir(config);
                if (dir === 'ltr') {
                    return 'is-mirror-x';
                }
                if (dir === 'ttb') {
                    return 'is-mirror-y';
                }
                return '';
            },
            // 轮播方向 class
            layout_banner_dir_class(config) {
                var motion = this.layout_banner_motion(config);
                if (['slide', 'cover', 'cube', 'card'].indexOf(motion) < 0) {
                    return '';
                }
                return ' is-dir-' + this.layout_banner_motion_dir(config);
            },
            // 轮播滑动 class
            layout_banner_slide_class(a, b, c, i) {
                var key = this.layout_banner_key(a, b, c);
                if ((this.banner_pos[key] || 0) === i) {
                    return 'on';
                }
                if (this.banner_leave[key] === i) {
                    return 'leave';
                }
                return '';
            },
            // 轮播动效样式
            layout_banner_motion_style(config) {
                var motion = this.layout_banner_motion(config);
                if (['zoom', 'rise', 'cover', 'cube', 'card'].indexOf(motion) < 0) {
                    return '';
                }
                return 'animation-duration:' + this.layout_banner_speed(config) + 'ms;';
            },
            // 轮播移动
            layout_banner_move(a, b, c, next) {
                var key = this.layout_banner_key(a, b, c);
                var cur = this.banner_pos[key] || 0;
                next = parseInt(next, 10) || 0;
                if (next < 0) {
                    next = 0;
                }
                if (cur !== next) {
                    this.$set(this.banner_leave, key, cur);
                    if (!this._banner_leave_timer) {
                        this._banner_leave_timer = {};
                    }
                    if (this._banner_leave_timer[key]) {
                        clearTimeout(this._banner_leave_timer[key]);
                    }
                    var self = this;
                    var born = cur;
                    this._banner_leave_timer[key] = setTimeout(function () {
                        if (self.banner_leave[key] === born) {
                            self.$set(self.banner_leave, key, -1);
                        }
                    }, 2100);
                }
                this.$set(this.banner_pos, key, next);
            },
            // 轮播盒始终跟模块同宽。分屏高度优先小屏，样式类再按屏幕覆盖
            layout_screen_h_class(config) {
                var mf = ((config || {}).frontend_config || {}).media_fixed || {};
                return String(mf.media_container_style || '').indexOf('--mf-h-') >= 0 ? 'has-screen-h' : '';
            },
            // 轮播容器样式
            layout_banner_box_style(config) {
                var mf = ((config || {}).frontend_config || {}).media_fixed || {};
                var style = String(mf.media_container_style || '');
                style = style.replace(/(?:^|;)\s*max-width\s*:[^;]*/gi, '').replace(/(?:^|;)\s*width\s*:[^;]*/gi, '');
                style = style.replace(/;;+/g, ';').replace(/^\s*;\s*/, '');
                if (style && style.slice(-1) !== ';') {
                    style += ';';
                }
                var sm = style.match(/--mf-h-sm\s*:\s*([0-9.]+)px/);
                var md = style.match(/--mf-h-md\s*:\s*([0-9.]+)px/);
                var h = sm ? sm[1] : (md ? md[1] : '');
                if (h && !/(?:^|;)\s*height\s*:\s*[0-9.]/.test(style)) {
                    style += 'height:' + h + 'px;';
                }
                return style + 'width:100%;';
            },
            // 轮播图片样式
            layout_banner_image_style(config) {
                var mf = ((config || {}).frontend_config || {}).media_fixed || {};
                var box = String(mf.media_container_style || '');
                var style = 'width:100%;display:block;';
                if (/(?:^|;)\s*height\s*:\s*[0-9.]/.test(box) || /--mf-h-(?:sm|md|lg)\s*:/.test(box)) {
                    style += 'height:100%;';
                }
                var radius = box.match(/(?:^|;)\s*border-radius\s*:[^;]*/i);
                if (radius) {
                    style += radius[0].replace(/^;/, '') + ';';
                }
                return style;
            },
            // 轮播键
            layout_banner_key(a, b, c) {
                return a + '-' + b + '-' + c;
            },
            // 轮播当前
            layout_banner_at(a, b, c) {
                return this.banner_pos[this.layout_banner_key(a, b, c)] || 0;
            },
            // 轮播变更
            layout_banner_change(a, b, c, e) {
                var cur = e && e.detail ? e.detail.current : 0;
                this.$set(this.banner_pos, this.layout_banner_key(a, b, c), cur || 0);
            },
            // 轮播选中某页
            layout_banner_pick(a, b, c, idx) {
                this.layout_banner_move(a, b, c, idx);
                this.$set(this.banner_clock, this.layout_banner_key(a, b, c), Date.now());
            },
            // 轮播进度条推进
            layout_banner_progress_go(a, b, c, e) {
                var point = (e && e.detail) || {};
                var x = point.x;
                var y = point.y;
                if (e && e.changedTouches && e.changedTouches[0]) {
                    x = e.changedTouches[0].clientX;
                    y = e.changedTouches[0].clientY;
                }
                var self = this;
                var id = '#banner-progress-' + a + '-' + b + '-' + c;
                uni.createSelectorQuery().in(this).select(id).boundingClientRect(function (rect) {
                    if (!rect) {
                        return;
                    }
                    var pages = 1;
                    var node = self.propData && self.propData[a] && self.propData[a].children && self.propData[a].children[b] && self.propData[a].children[b].children && self.propData[a].children[b].children[c];
                    if (node && node.config && node.config.data_list) {
                        pages = node.config.data_list.length || 1;
                    }
                    var side = rect.height > rect.width;
                    var ratio = side ? ((rect.bottom - y) / (rect.height || 1)) : ((x - rect.left) / (rect.width || 1));
                    if (ratio < 0) {
                        ratio = 0;
                    }
                    if (ratio > 0.999) {
                        ratio = 0.999;
                    }
                    var idx = Math.floor(ratio * pages);
                    if (idx < 0) {
                        idx = 0;
                    }
                    if (idx >= pages) {
                        idx = pages - 1;
                    }
                    self.layout_banner_pick(a, b, c, idx);
                }).exec();
            },
            // 轮播颜色
            layout_banner_color(config, active) {
                var raw = config ? (active ? config.carousel_nav_active_color : config.carousel_nav_color) : '';
                raw = String(raw || '').trim();
                if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(raw) || /^(rgb|rgba|hsl|hsla)\([0-9a-zA-Z\s.,%/]+\)$/.test(raw)) {
                    return raw;
                }
                return active ? this.indicator_active_color : '';
            },
            // 轮播位置
            layout_banner_pos(config) {
                var pos = config && config.carousel_nav_position;
                if (['tl', 'tc', 'tr', 'ml', 'mr', 'bl', 'bc', 'br'].indexOf(pos) === -1) {
                    return this.layout_banner_nav(config) === 'number' ? 'br' : 'bc';
                }
                return pos;
            },
            // 轮播侧边
            layout_banner_side(config) {
                return ['tl', 'ml', 'bl', 'tr', 'mr', 'br'].indexOf(this.layout_banner_pos(config)) >= 0;
            },
            // 轮播指示器内边距样式
            layout_banner_inset_style(config) {
                var n = parseInt(config && config.carousel_nav_inset, 10);
                if (isNaN(n)) {
                    n = 10;
                }
                n = Math.max(0, Math.min(80, n));
                return '--roll-nav-inset:' + n + 'px;';
            },
            // 轮播自动
            layout_banner_auto(config) {
                return !(config && (config.carousel_autoplay === 0 || config.carousel_autoplay === '0' || config.carousel_autoplay === false));
            },
            // 轮播间隔
            layout_banner_interval(config) {
                var n = parseInt(config && config.carousel_interval, 10);
                if (isNaN(n) || n < 1) {
                    n = 3;
                }
                if (n > 30) {
                    n = 30;
                }
                return n * 1000;
            },
            // 轮播速度
            layout_banner_speed(config) {
                var n = parseInt(config && config.carousel_speed, 10);
                if (isNaN(n) || n < 200) {
                    n = 600;
                }
                if (n > 2000) {
                    n = 2000;
                }
                return n;
            },
            // 轮播字段颜色
            layout_banner_field_color(config, key, fallback) {
                var raw = String((config && config[key]) || '').trim();
                if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(raw) || /^(rgb|rgba|hsl|hsla)\([0-9a-zA-Z\s.,%/]+\)$/.test(raw)) {
                    return raw;
                }
                return fallback;
            },
            // 轮播数字指示器样式
            layout_banner_fraction_style(config) {
                var size = parseInt(config && config.carousel_nav_font_size, 10);
                var pad = parseInt(config && config.carousel_nav_pad, 10);
                var radius = parseInt(config && config.carousel_nav_radius, 10);
                var border = parseInt(config && config.carousel_nav_border_width, 10);
                if (isNaN(border) || border < 0) {
                    border = 1;
                }
                if (border > 10) {
                    border = 10;
                }
                return 'font-size:' + (size >= 10 ? size : 12) + 'px;padding:' + (pad > 0 ? pad : 6) + 'px;border-radius:' + (radius > 0 ? radius : 20) + 'px;background:' + this.layout_banner_field_color(config, 'carousel_nav_color', 'rgba(0,0,0,.45)') + ';color:' + this.layout_banner_field_color(config, 'carousel_nav_text_color', 'rgba(255,255,255,.75)') + ';border:' + border + 'px solid ' + this.layout_banner_field_color(config, 'carousel_nav_border_color', 'rgba(255,255,255,.65)') + ';box-sizing:border-box;';
            },
            // 轮播数字当前页样式
            layout_banner_fraction_cur_style(config) {
                var size = parseInt(config && config.carousel_nav_font_active_size, 10);
                return 'color:' + this.layout_banner_field_color(config, 'carousel_nav_text_active_color', '#fff') + ';font-size:' + (size >= 10 ? size : 14) + 'px;';
            },
            // 轮播进度轨道样式
            layout_banner_progress_track_style(config) {
                var radius = parseInt(config && config.carousel_nav_radius, 10);
                var width = parseInt(config && config.carousel_nav_width, 10);
                var height = parseInt(config && config.carousel_nav_height, 10);
                var size = parseInt(config && config.carousel_nav_size, 10);
                var css = '--roll-wait:' + this.layout_banner_interval(config) + 'ms;';
                css += '--roll-nav-color:' + this.layout_banner_field_color(config, 'carousel_nav_color', 'rgba(255,255,255,.35)') + ';';
                css += '--roll-nav-active:' + this.layout_banner_field_color(config, 'carousel_nav_active_color', '#fff') + ';';
                css += '--roll-nav-radius:' + (radius > 0 ? radius : 2) + 'px;';
                if (!isNaN(width) && width > 0) {
                    css += '--roll-nav-w:' + width + 'px;';
                }
                if (!isNaN(height) && height > 0) {
                    css += '--roll-nav-h:' + height + 'px;';
                } else if (!isNaN(size) && size > 0) {
                    css += '--roll-nav-h:' + size + 'px;';
                }
                return css;
            },
            // 轮播圆点样式
            layout_banner_dot_style(config, on) {
                var kind = this.layout_banner_nav(config);
                var size = parseInt(config && config.carousel_nav_size, 10);
                var radius = parseInt(config && config.carousel_nav_radius, 10);
                var color = this.layout_banner_color(config, false);
                var active = this.layout_banner_color(config, true);
                var css = '';
                if (kind === 'line') {
                    var bar_w = parseInt(config && config.carousel_nav_width, 10);
                    var bar_h = parseInt(config && config.carousel_nav_height, 10);
                    var len = (!isNaN(bar_w) && bar_w > 0) ? bar_w : (size > 0 ? size : 14);
                    var thick = (!isNaN(bar_h) && bar_h > 0) ? bar_h : 3;
                    if (this.layout_banner_side(config)) {
                        css += 'width:' + thick + 'px;height:' + len + 'px;';
                    } else {
                        css += 'width:' + len + 'px;height:' + thick + 'px;';
                    }
                } else if (size > 0) {
                    css += (kind === 'progress' ? 'height:' : 'width:') + size + 'px;';
                    if (kind === 'dot' || kind === 'number') {
                        css += 'height:' + size + 'px;';
                    }
                }
                if (radius > 0) {
                    css += 'border-radius:' + radius + 'px;';
                }
                if (kind === 'number') {
                    css += on ? ('background:' + active + ';color:#fff;') : ('color:' + (color || '#888') + ';');
                } else {
                    css += 'background:' + (on ? active : (color || 'rgba(0,0,0,.22)')) + ';';
                }
                return css;
            },
            // 轮播定时推进
            layout_banner_tick() {
                var pages = this.propData || [];
                var i, j, k, page, col, mod, len, key, cur;
                for (i = 0; i < pages.length; i++) {
                    page = pages[i];
                    if (!page || !page.children) {
                        continue;
                    }
                    for (j = 0; j < page.children.length; j++) {
                        col = page.children[j];
                        if (!col || !col.children) {
                            continue;
                        }
                        for (k = 0; k < col.children.length; k++) {
                            mod = col.children[k];
                            if (!mod || mod.value !== 'many-images' || !mod.config || mod.config.view_list_show_style === 'rolling' || mod.config.view_list_show_style === 'list') {
                                continue;
                            }
                            if (this.layout_banner_motion(mod.config) === 'slide' || !this.layout_banner_auto(mod.config)) {
                                continue;
                            }
                            len = (mod.config.data_list || []).length;
                            if (len < 2) {
                                continue;
                            }
                            key = this.layout_banner_key(i, j, k);
                            var last = this.banner_clock[key] || 0;
                            var now = Date.now();
                            if (now - last < this.layout_banner_interval(mod.config)) {
                                continue;
                            }
                            this.$set(this.banner_clock, key, now);
                            cur = this.banner_pos[key] || 0;
                            this.layout_banner_move(i, j, k, (cur + 1) % len);
                        }
                    }
                }
            },
            // 滚动值
            layout_rolling_value(config) {
                return ((config || {}).view_list_show_style_value_arr) || {};
            },
            // 滚动开关是否打开
            layout_rolling_flag(val) {
                return val === true || val === 1 || val === '1';
            },
            // 滚动是否自动播放
            layout_rolling_is_auto_play(config) {
                return this.layout_rolling_flag(this.layout_rolling_value(config).is_auto_play);
            },
            // 自动播放间隔（毫秒），配置为秒，默认 3，最大 30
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
            // 滚动是否显示指示点
            layout_rolling_is_nav_dot(config) {
                var fc = (config || {}).frontend_config || {};
                if (String(fc.nav_dot_ent || '').indexOf('slides-rolling-not-dot') >= 0) {
                    return false;
                }
                return this.layout_rolling_flag(this.layout_rolling_value(config).is_nav_dot);
            },
            // 滚动每项宽度，默认 200
            layout_rolling_item_width(config) {
                return parseInt(this.layout_rolling_value(config).item_width || 200, 10) || 200;
            },
            // 滚动每项间距，默认 20
            layout_rolling_item_margin(config) {
                // 与网格共用 style_gap；旧滚动弹窗 item_margin 仅作兼容
                var gap = this.layout_list_item_gap(config);
                if (gap > 0 || (config && config.style_gap !== undefined && config.style_gap !== null && String(config.style_gap) !== '')) {
                    return gap;
                }
                var m = this.layout_rolling_value(config).item_margin;
                if (m === undefined || m === null || m === '') {
                    return 10;
                }
                var n = parseInt(m, 10);
                return isNaN(n) ? 10 : n;
            },
            // 与 PC 一致：配置宽 + item_style，项间距 margin-right 放最后避免被卡片 margin 简写盖掉
            layout_rolling_item_style(config) {
                var w = this.layout_rolling_item_width(config);
                var m = this.layout_rolling_item_margin(config);
                return 'width:' + w + 'px;flex-shrink:0;box-sizing:border-box;' + this.layout_item_card_style(config) + 'margin-right:' + m + 'px;';
            },
            // 数据魔方滚动：宽不超过格子，尺寸由滚动容器上的变量给出
            layout_dmc_roll_item_style(config) {
                var m = this.layout_rolling_item_margin(config);
                return 'width:var(--dmc-roll-w) !important;max-width:100%;flex-shrink:0;box-sizing:border-box;' + this.layout_item_card_style(config) + 'margin-right:' + m + 'px;';
            },
            // 数据魔方文章滚动图，高度跟格子算出的边长
            layout_dmc_roll_image_style() {
                return 'display:block;width:100% !important;height:var(--dmc-roll-img-h) !important;max-height:var(--dmc-roll-img-h) !important;overflow:hidden;';
            },
            // 量数据魔方文章列表图的实际宽度
            layout_dmc_walk(node, className) {
                while (node) {
                    if (node.classList && node.classList.contains(className)) {
                        return node;
                    }
                    node = node.parentNode;
                }
                return null;
            },
            // 数据魔方列表图测量
            layout_dmc_measure_list_photos() {
                var root = this.$el;
                if (!root || !root.querySelectorAll) {
                    return;
                }
                var nodes = root.querySelectorAll('.item-data-magic .dmc-list-photo[data-cell]');
                var next = {};
                var seen = {};
                var i;
                for (i = 0; i < nodes.length; i++) {
                    var key = nodes[i].getAttribute('data-cell');
                    if (!key || seen[key]) {
                        continue;
                    }
                    seen[key] = 1;
                    var col = this.layout_dmc_walk(nodes[i], 'item');
                    var width = col ? col.clientWidth : nodes[i].clientWidth;
                    if (!(width > 8)) {
                        continue;
                    }
                    var side = Math.floor(width);
                    var cell = this.layout_dmc_walk(nodes[i], 'item-data-magic');
                    var text = 0;
                    var moduleItem = nodes[i].parentNode;
                    var bottom = moduleItem && moduleItem.querySelector ? moduleItem.querySelector('.item-info') : null;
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
                    next[key] = side;
                }
                var map = this.dmc_list_side || {};
                var keys = [];
                for (var k in next) {
                    if (Object.prototype.hasOwnProperty.call(next, k)) {
                        keys.push(k);
                    }
                }
                var changed = keys.length !== 0 && (function () {
                    for (var n = 0; n < keys.length; n++) {
                        if (map[keys[n]] !== next[keys[n]]) {
                            return true;
                        }
                    }
                    return false;
                })();
                if (changed) {
                    this.dmc_list_side = next;
                }
            },
            // 文章列表图容器，高度按列宽，格子不够高时缩小
            layout_dmc_list_box_style(cellKey) {
                var h = (this.dmc_list_side || {})[String(cellKey)] || 0;
                if (!(h > 0)) {
                    return 'display:block;width:100%;height:0;overflow:hidden;';
                }
                return 'display:block;width:100%;height:' + h + 'px !important;overflow:hidden;';
            },
            // 文章列表图本身的宽高
            layout_dmc_list_img_style(cellKey) {
                var h = (this.dmc_list_side || {})[String(cellKey)] || 0;
                if (!(h > 0)) {
                    return 'display:block;width:100%;height:0;';
                }
                return 'display:block;width:100% !important;height:' + h + 'px !important;';
            },

            // 图片魔方：是否新网格（is_grid / density / start-end）
            layout_magic_cube_is_grid(config) {
                config = config || {};
                var fc = config.frontend_config || {};
                if (parseInt(fc.is_grid || 0, 10) === 1) {
                    return true;
                }
                if (config.magic_cube_density || fc.magic_cube_density) {
                    return true;
                }
                var list = config.data_list || [];
                for (var i = 0; i < list.length; i++) {
                    if (list[i] && list[i].start && list[i].end) {
                        return true;
                    }
                }
                return false;
            },

            // 魔方密度，只取 4、6、8
            layout_magic_cube_density(config) {
                config = config || {};
                var fc = config.frontend_config || {};
                var d = parseInt(config.magic_cube_density || fc.magic_cube_density || 4, 10);
                if ([4, 6, 8].indexOf(d) < 0) {
                    d = 4;
                }
                return d;
            },

            // 魔方格子之间的间距
            layout_magic_cube_gap(config) {
                config = config || {};
                var fc = config.frontend_config || {};
                var gap = 0;
                if (config.magic_cube_gap !== undefined && config.magic_cube_gap !== null && config.magic_cube_gap !== '') {
                    gap = parseInt(config.magic_cube_gap, 10) || 0;
                } else if (config.style_margin !== undefined && config.style_margin !== '' && config.style_margin_top === undefined) {
                    gap = parseInt(config.style_margin, 10) || 0;
                } else {
                    var m = String(fc.list_ent || '').match(/module-list-content-avg-(\d+)/);
                    if (m) {
                        gap = parseInt(m[1], 10) || 0;
                    }
                }
                return gap;
            },

            // 魔方网格的列、行和间距
            layout_magic_cube_grid_style(config) {
                var d = this.layout_magic_cube_density(config);
                var gap = this.layout_magic_cube_gap(config);
                return 'display:grid;grid-template-columns:repeat(' + d + ',minmax(0,1fr));grid-template-rows:repeat(' + d + ',minmax(0,1fr));gap:' + gap + 'px;';
            },

            // 魔方一块占的网格位置
            layout_magic_cube_item_style(item) {
                item = item || {};
                var start = item.start || {};
                var end = item.end || {};
                var sx = parseInt(start.x || 1, 10);
                var sy = parseInt(start.y || 1, 10);
                var ex = parseInt(end.x || sx, 10) + 1;
                var ey = parseInt(end.y || sy, 10) + 1;
                return 'grid-column:' + sx + ' / ' + ex + ';grid-row:' + sy + ' / ' + ey + ';';
            },

            // 自定义画布断点设计宽
            layout_custom_bp_width(bp) {
                return bp === 'lg' ? 1200 : (bp === 'md' ? 768 : 390);
            },
            // 自定义画布可用窗口宽
            layout_custom_window_width() {
                try {
                    var info = uni.getSystemInfoSync() || {};
                    return parseInt(info.windowWidth, 10) || parseInt(info.screenWidth, 10) || 390;
                } catch (e) {
                    return 390;
                }
            },
            // 优先用画布实测宽度；未测到时再退回 windowWidth（H5 整页很宽、画布很窄时必须用实测）
            layout_custom_render_width() {
                var m = parseFloat(this.layout_custom_view_width) || 0;
                if (m > 0) {
                    return m;
                }
                return this.layout_custom_window_width();
            },
            // 测量自定义画布实际渲染宽
            layout_custom_measure_width() {
                var self = this;
                this.$nextTick(function () {
                    try {
                        uni.createSelectorQuery()
                            .in(self)
                            .select('.module-custom-canvas')
                            .boundingClientRect(function (rect) {
                                if (!rect || !(rect.width > 0)) {
                                    return;
                                }
                                var w = Math.round(rect.width * 100) / 100;
                                if (Math.abs(w - (parseFloat(self.layout_custom_view_width) || 0)) < 0.5) {
                                    return;
                                }
                                self.layout_custom_view_width = w;
                            })
                            .exec();
                    } catch (e) {}
                });
            },
            // 按窗口宽取当前断点
            layout_custom_window_bp() {
                var w = this.layout_custom_render_width();
                if (w >= 1200) { return 'lg'; }
                if (w >= 768) { return 'md'; }
                return 'sm';
            },
            // 设计像素按「画布实际宽 / 设计宽」等比
            layout_custom_unit(px, design_w) {
                var n = parseFloat(px);
                if (isNaN(n) || n === 0) { return '0px'; }
                var dw = parseFloat(design_w) || 390;
                if (dw <= 0) { dw = 390; }
                var scale = this.layout_custom_render_width() / dw;
                return (Math.round(n * scale * 100) / 100) + 'px';
            },
            // 断点屏是否有内容
            layout_custom_screen_has_content(screen) {
                var list = (screen && screen.custom_list) || [];
                if (!list.length) { return false; }
                for (var i = 0; i < list.length; i++) {
                    var it = list[i];
                    if (it && it.key && it.is_enable != '0' && it.is_enable !== 0) {
                        return true;
                    }
                }
                return false;
            },
            // 解析当前应使用的断点屏配置
            layout_custom_resolve_screen(config) {
                config = config || {};
                var screens = config.screens;
                var bp = this.layout_custom_window_bp();
                if (!screens || typeof screens !== 'object') {
                    var legacy_w = parseInt(config.canvas_width, 10) || 390;
                    if (legacy_w <= 0) { legacy_w = 390; }
                    var legacy_h = parseInt(config.canvas_height, 10);
                    if (isNaN(legacy_h) || legacy_h < 0) { legacy_h = 100; }
                    return {
                        bp: bp,
                        canvas_width: legacy_w,
                        canvas_height: legacy_h,
                        custom_list: config.custom_list || []
                    };
                }
                var order = bp === 'sm' ? ['sm', 'md', 'lg'] : (bp === 'md' ? ['md', 'lg', 'sm'] : ['lg', 'md', 'sm']);
                var key = bp;
                for (var i = 0; i < order.length; i++) {
                    if (this.layout_custom_screen_has_content(screens[order[i]])) {
                        key = order[i];
                        break;
                    }
                }
                var screen = screens[key] || {};
                var sh = parseInt(screen.canvas_height, 10);
                if (isNaN(sh) || sh < 0) { sh = 100; }
                return {
                    bp: key,
                    canvas_width: this.layout_custom_bp_width(key),
                    canvas_height: sh,
                    custom_list: screen.custom_list || []
                };
            },
            // 当前生效的自定义屏配置
            layout_custom_active_config(config) {
                var resolved = this.layout_custom_resolve_screen(config);
                var w = resolved.canvas_width;
                // 循环多列时与 DIY/编辑器一致：设计坐标按「断点宽/列数」；纵向滑动是行数，不缩宽
                var loop = !(String((config || {}).data_source_is_loop) === '0');
                var is_custom = String((config || {}).is_custom_data || '0') === '1';
                var ds = (config || {}).data_source || '';
                var dir = String((config || {}).data_source_direction || 'vertical');
                var col = this.layout_custom_ds_col(config);
                if (loop && is_custom && ds && col > 1 && dir !== 'vertical-scroll') {
                    w = Math.max(1, Math.floor(w / col));
                }
                return {
                    canvas_width: w,
                    canvas_height: resolved.canvas_height,
                    custom_list: resolved.custom_list
                };
            },
            // 当前生效的自定义元素列表
            layout_custom_active_list(config) {
                return this.layout_custom_resolve_screen(config).custom_list || [];
            },
            // 自定义动态数据行列表
            layout_custom_ds_rows(config) {
                config = config || {};
                var ds = config.data_source || '';
                var loop = !(String(config.data_source_is_loop) === '0');
                var dsc = config.data_source_content || {};
                var rows = [];
                if (ds) {
                    var dtype = parseInt(dsc.data_type, 10) || 0;
                    if (dtype === 1 && Array.isArray(dsc.data_auto_list) && dsc.data_auto_list.length) {
                        rows = dsc.data_auto_list.map(function (it) {
                            return { data: it, id: (it && it.id) || '' };
                        });
                    } else if (Array.isArray(dsc.data_list) && dsc.data_list.length) {
                        rows = dsc.data_list;
                    }
                }
                if (!loop || !ds || !rows.length) {
                    return [{}];
                }
                return rows;
            },
            // 动态数据行展开
            layout_custom_ds_row_data(row, config) {
                row = row || {};
                config = config || {};
                var data = {};
                // 指定商品/文章/筛选结果在 row.data；无 data 时用行自身
                if (row.data && typeof row.data === 'object' && !Array.isArray(row.data)) {
                    data = Object.assign({}, row.data);
                } else if (row && typeof row === 'object') {
                    data = Object.assign({}, row);
                    delete data.new_title;
                    delete data.new_cover;
                    delete data.data_id;
                }
                // 对齐 DIY：指定数据可覆盖封面/标题
                var cover = '';
                if (row.new_cover != null && row.new_cover !== '') {
                    if (Array.isArray(row.new_cover) && row.new_cover[0] && row.new_cover[0].url) {
                        cover = String(row.new_cover[0].url);
                    } else if (typeof row.new_cover === 'object' && row.new_cover.url) {
                        cover = String(row.new_cover.url);
                    } else if (typeof row.new_cover !== 'object') {
                        cover = String(row.new_cover);
                    }
                }
                if (cover) {
                    data.images = cover;
                    data.cover = cover;
                }
                if (row.new_title) {
                    data.title = String(row.new_title);
                }
                return data;
            },
            // 嵌套字段取值
            layout_custom_nested_get(obj, path) {
                if (!obj || path == null || path === '') {
                    return '';
                }
                var keys = String(path).split('.');
                var cur = obj;
                for (var i = 0; i < keys.length; i++) {
                    if (cur == null || typeof cur !== 'object' || cur[keys[i]] == null) {
                        return '';
                    }
                    cur = cur[keys[i]];
                }
                if (typeof cur === 'object') {
                    return '';
                }
                return String(cur);
            },
            // 数据源字段 id
            layout_custom_field_id(field) {
                if (field == null || field === '') {
                    return '';
                }
                if (typeof field === 'object') {
                    return field.id == null ? '' : field.id;
                }
                return field;
            },
            // 嵌套取值原始值
            layout_custom_nested_get_raw(obj, path) {
                if (!obj || path == null || path === '') {
                    return undefined;
                }
                var keys = String(path).split('.');
                var cur = obj;
                for (var i = 0; i < keys.length; i++) {
                    if (cur == null || typeof cur !== 'object' || cur[keys[i]] == null) {
                        return undefined;
                    }
                    cur = cur[keys[i]];
                }
                return cur;
            },
            // 规范化条件显示配置
            layout_custom_condition_normalize(cond) {
                cond = cond || {};
                var field = String(cond.field == null ? '' : cond.field);
                if (field.indexOf('{|}') >= 0) {
                    field = field.split('{|}')[0];
                }
                var type = String(cond.type == null ? '' : cond.type);
                var allow = ['is-empty', 'is-not-empty', 'greater-than', 'less-than', 'equal', 'contains', 'does-not-contain'];
                if (allow.indexOf(type) < 0) {
                    type = '';
                }
                return { field: field, type: type, value: (cond.value == null ? '' : cond.value) };
            },
            // 条件匹配判断
            layout_custom_condition_match(val, type, expect) {
                var s = (val == null) ? '' : String(val);
                var es = (expect == null) ? '' : String(expect);
                var en = Number(expect);
                var is_num_like = function (v) {
                    if (typeof v === 'number' && isFinite(v)) {
                        return true;
                    }
                    if (typeof v !== 'string') {
                        return false;
                    }
                    var t = String(v).trim();
                    return t !== '' && isFinite(Number(t));
                };
                switch (type) {
                    case 'contains':
                    case 'does-not-contain':
                        if (es === '') {
                            return true;
                        }
                        var hit = s.indexOf(es) >= 0;
                        return type === 'contains' ? hit : !hit;
                    case 'is-empty':
                    case 'is-not-empty': {
                        var empty = false;
                        if (Array.isArray(val)) {
                            empty = val.length === 0;
                        } else if (val && typeof val === 'object') {
                            empty = Object.keys(val).length === 0;
                        } else {
                            var ts = String(s).trim();
                            empty = (ts === '' || ts === '{}' || ts === '[]');
                        }
                        return type === 'is-empty' ? empty : !empty;
                    }
                    case 'greater-than':
                    case 'less-than':
                    case 'equal': {
                        var num;
                        if (is_num_like(val)) {
                            num = Number(val);
                        } else if (Array.isArray(val)) {
                            num = val.length;
                        } else if (typeof val === 'string') {
                            num = s.length;
                        } else if (val && typeof val === 'object') {
                            num = Object.keys(val).length;
                        } else {
                            return true;
                        }
                        if (type === 'greater-than') {
                            return num > en;
                        }
                        if (type === 'less-than') {
                            return num < en;
                        }
                        return num === en;
                    }
                    default:
                        return true;
                }
            },
            // 组件是否通过条件显示
            layout_custom_el_condition_pass(cel, dsrow, config) {
                var cd = (cel && cel.com_data) || {};
                var c = this.layout_custom_condition_normalize(cd.condition);
                if (!c.field || !c.type) {
                    return true;
                }
                var src = this.layout_custom_ds_row_data(dsrow, config);
                var raw = this.layout_custom_nested_get_raw(src, c.field);
                if (raw === undefined && dsrow && dsrow.data) {
                    raw = this.layout_custom_nested_get_raw(dsrow.data, c.field);
                }
                if (raw === undefined || raw === null) {
                    return true;
                }
                return this.layout_custom_condition_match(raw, c.type, c.value);
            },
            // 自定义 frontend_config
            layout_custom_fc(config) {
                return (config && config.frontend_config) || {};
            },
            // 自定义行列间距
            layout_custom_gap(config, which) {
                config = config || {};
                var fc = this.layout_custom_fc(config);
                var key = which === 'row' ? 'row_gap' : 'column_gap';
                var style_key = which === 'row' ? 'style_row_gap' : 'style_column_gap';
                var n = parseInt(fc[key] != null ? fc[key] : config[style_key], 10);
                if (isNaN(n)) {
                    n = 8;
                }
                return Math.max(0, n);
            },
            // 自定义是否滑动铺满
            layout_custom_is_scroll(config) {
                var dir = String((config && config.data_source_direction) || '');
                if (dir !== 'vertical-scroll' && dir !== 'horizontal') {
                    return false;
                }
                var rows = this.layout_custom_ds_rows(config);
                var ds = config && config.data_source;
                var loop = !(String(config && config.data_source_is_loop) === '0');
                return !!(ds && loop && rows.length > 0);
            },
            // 自定义是否自动播放
            layout_custom_is_roll(config) {
                return !(config && (config.is_roll === 0 || config.is_roll === '0' || config.is_roll === false));
            },
            // 自定义轮播间隔秒
            layout_custom_roll_interval(config) {
                var n = parseInt(config && config.interval_time, 10);
                if (!(n >= 1 && n <= 30)) {
                    n = 3;
                }
                return n * 1000;
            },
            // 自定义指示器样式
            layout_custom_nav_style(config) {
                var nav = config && config.carousel_nav_style;
                if (['none', 'dot', 'number', 'line', 'progress'].indexOf(nav) === -1) {
                    nav = (config && (config.indicator_is_show === 1 || config.indicator_is_show === '1')) ? 'dot' : 'none';
                }
                return nav;
            },
            // 自定义指示器位置
            layout_custom_nav_pos(config) {
                var pos = config && config.carousel_nav_position;
                if (['tl', 'tc', 'tr', 'ml', 'mr', 'bl', 'bc', 'br'].indexOf(pos) === -1) {
                    return this.layout_custom_nav_style(config) === 'number' ? 'br' : 'bc';
                }
                return pos;
            },
            // 自定义指示器是否侧边
            layout_custom_nav_side(config) {
                return ['tl', 'ml', 'bl', 'tr', 'mr', 'br'].indexOf(this.layout_custom_nav_pos(config)) >= 0;
            },
            // 自定义指示器容器样式
            layout_custom_nav_box_style(config) {
                return this.layout_banner_inset_style(config);
            },
            // 进度条：用 interval_time 作为 --roll-wait，并带上激活色等变量
            layout_custom_progress_style(config) {
                var css = this.layout_custom_nav_box_style(config);
                var n = parseInt(config && config.interval_time, 10);
                if (!(n >= 1 && n <= 30)) {
                    n = 3;
                }
                css += '--roll-wait:' + (n * 1000) + 'ms;';
                css += '--roll-nav-color:' + this.layout_banner_field_color(config, 'carousel_nav_color', 'rgba(0,0,0,.15)') + ';';
                css += '--roll-nav-active:' + this.layout_banner_field_color(config, 'carousel_nav_active_color', '#1677ff') + ';';
                var radius = parseInt(config && config.carousel_nav_radius, 10);
                var width = parseInt(config && config.carousel_nav_width, 10);
                var height = parseInt(config && config.carousel_nav_height, 10);
                if (radius > 0) {
                    css += '--roll-nav-radius:' + radius + 'px;';
                }
                if (width > 0) {
                    css += '--roll-nav-w:' + width + 'px;';
                }
                if (height > 0) {
                    css += '--roll-nav-h:' + height + 'px;';
                }
                return css;
            },
            // 自定义是否显示指示器
            layout_custom_indicator_show(config) {
                return !!(this.layout_custom_nav_style(config) !== 'none' && this.layout_custom_roll_page_count(config) > 1);
            },
            // 对齐 DIY get_swiper_list：切屏=按列切页；平移=每条一页
            layout_custom_roll_is_cut(config) {
                return (config && config.rolling_fashion) === 'cut-screen';
            },
            // 自定义轮播页数据
            layout_custom_roll_slides(config) {
                var rows = this.layout_custom_ds_rows(config);
                var col = Math.max(1, this.layout_custom_ds_col(config));
                if (this.layout_custom_roll_is_cut(config)) {
                    var pages = [];
                    for (var i = 0; i < rows.length; i += col) {
                        pages.push({ items: rows.slice(i, i + col) });
                    }
                    return pages.length ? pages : [{ items: [{}] }];
                }
                var slides = [];
                for (var j = 0; j < rows.length; j++) {
                    slides.push({ items: [rows[j]] });
                }
                return slides.length ? slides : [{ items: [{}] }];
            },
            // 自定义轮播一屏显示数
            layout_custom_roll_display(config) {
                // 切屏：一页一个 slide（页内自排 N 列）；平移：一次露出 N 个 slide
                return this.layout_custom_roll_is_cut(config) ? 1 : this.layout_custom_ds_col(config);
            },
            // 自定义轮播页数
            layout_custom_roll_page_count(config) {
                var rows = this.layout_custom_ds_rows(config);
                var col = Math.max(1, this.layout_custom_ds_col(config));
                return Math.max(1, Math.ceil(rows.length / col));
            },
            // 自定义轮播页样式
            layout_custom_roll_page_style(config) {
                if (!this.layout_custom_roll_is_cut(config)) {
                    return 'width:100%;height:100%;box-sizing:border-box;';
                }
                var dir = String((config && config.data_source_direction) || '');
                var col_gap = this.layout_custom_gap(config, 'column');
                var row_gap = this.layout_custom_gap(config, 'row');
                if (dir === 'vertical-scroll') {
                    return 'display:flex;flex-direction:column;width:100%;height:100%;box-sizing:border-box;row-gap:' + row_gap + 'px;';
                }
                return 'display:flex;flex-direction:row;flex-wrap:nowrap;width:100%;height:100%;box-sizing:border-box;column-gap:' + col_gap + 'px;';
            },
            // 自定义轮播页索引列表
            layout_custom_roll_pages(config) {
                var n = this.layout_custom_roll_page_count(config);
                var arr = [];
                for (var i = 0; i < n; i++) {
                    arr.push(i);
                }
                return arr;
            },
            // 自定义轮播状态键
            layout_custom_roll_key(a, b, c) {
                return String(a) + '-' + String(b) + '-' + String(c);
            },
            // 自定义轮播当前页
            layout_custom_roll_at(a, b, c) {
                var v = this.custom_roll_pos[this.layout_custom_roll_key(a, b, c)];
                return (typeof v === 'number' && v >= 0) ? v : 0;
            },
            // 自定义轮播页变更
            layout_custom_roll_change(a, b, c, config, e) {
                var cur = (e && e.detail && typeof e.detail.current === 'number') ? e.detail.current : 0;
                var pages = this.layout_custom_roll_page_count(config);
                var page = 0;
                if (this.layout_custom_roll_is_cut(config)) {
                    // 切屏：current 就是页码
                    page = cur % pages;
                } else {
                    var col = Math.max(1, this.layout_custom_ds_col(config));
                    page = Math.floor(cur / col) % pages;
                }
                if (page < 0) {
                    page = 0;
                }
                var key = this.layout_custom_roll_key(a, b, c);
                this.$set(this.custom_roll_pos, key, page);
            },
            // 纵向平移：负 next-margin 做行间距；横向改用 cell margin，避免小程序 next-margin 无效
            layout_custom_roll_next_margin(config) {
                config = config || {};
                if (this.layout_custom_roll_is_cut(config)) {
                    return '0px';
                }
                var dir = String(config.data_source_direction || '');
                if (dir === 'horizontal') {
                    return '0px';
                }
                var gap = this.layout_custom_gap(config, 'row');
                if (!(gap > 0)) {
                    return '0px';
                }
                return '-' + gap + 'px';
            },
            // 自定义轮播单元格样式
            layout_custom_roll_cell_style(config) {
                config = config || {};
                var item = this.layout_custom_ds_item_style(config);
                var dir = String(config.data_source_direction || '');
                // 切屏页内：按列宽均分
                if (this.layout_custom_roll_is_cut(config)) {
                    var col = Math.max(1, this.layout_custom_ds_col(config));
                    if (dir === 'horizontal') {
                        var cgap = this.layout_custom_gap(config, 'column');
                        return 'width:calc((100% - ' + ((col - 1) * cgap) + 'px) / ' + col + ');flex:0 0 auto;box-sizing:border-box;' + item;
                    }
                    return 'width:100%;flex:0 0 auto;box-sizing:border-box;' + item;
                }
                // 平移：用右边距做出列间距
                if (dir === 'horizontal') {
                    var gap = this.layout_custom_gap(config, 'column');
                    if (gap > 0) {
                        return 'width:calc(100% - ' + gap + 'px);margin-right:' + gap + 'px;box-sizing:border-box;' + item;
                    }
                }
                return 'width:100%;box-sizing:border-box;' + item;
            },
            // 从数据样式 CSS 解析上下内边距/外边距/边框，计入一屏高度（对齐 DIY）
            layout_custom_css_vert_space(css) {
                css = String(css || '');
                var pick = function (shorthand, top_key, bottom_key) {
                    var t = 0;
                    var b = 0;
                    var re_t = new RegExp(top_key + '\\s*:\\s*([\\d.]+)px', 'i');
                    var re_b = new RegExp(bottom_key + '\\s*:\\s*([\\d.]+)px', 'i');
                    var mt = css.match(re_t);
                    var mb = css.match(re_b);
                    if (mt) { t = parseFloat(mt[1]) || 0; }
                    if (mb) { b = parseFloat(mb[1]) || 0; }
                    if (!mt && !mb) {
                        var re = new RegExp(shorthand + '\\s*:\\s*([^;]+)', 'i');
                        var m = css.match(re);
                        if (m) {
                            var parts = String(m[1]).trim().split(/\s+/);
                            var nums = [];
                            for (var i = 0; i < parts.length; i++) {
                                var n = parseFloat(parts[i]);
                                nums.push(isNaN(n) ? 0 : n);
                            }
                            if (nums.length === 1) {
                                t = b = nums[0];
                            } else if (nums.length === 2 || nums.length === 3) {
                                t = nums[0];
                                b = nums[0];
                            } else if (nums.length >= 4) {
                                t = nums[0];
                                b = nums[2];
                            }
                        }
                    }
                    return t + b;
                };
                return pick('padding', 'padding-top', 'padding-bottom')
                    + pick('margin', 'margin-top', 'margin-bottom')
                    + pick('border-width', 'border-top-width', 'border-bottom-width');
            },
            // 自定义数据项垂直间距补偿
            layout_custom_item_vert_space(config) {
                config = config || {};
                // 优先原始字段，其次 frontend_config.item_style
                var keys = [
                    ['style_data_padding_top', 'style_data_padding_bottom'],
                    ['style_data_margin_top', 'style_data_margin_bottom'],
                    ['style_data_border_width_top', 'style_data_border_width_bottom']
                ];
                var sum = 0;
                var has_raw = false;
                for (var i = 0; i < keys.length; i++) {
                    var a = config[keys[i][0]];
                    var b = config[keys[i][1]];
                    if (a !== undefined && a !== null && a !== '') {
                        sum += parseFloat(a) || 0;
                        has_raw = true;
                    }
                    if (b !== undefined && b !== null && b !== '') {
                        sum += parseFloat(b) || 0;
                        has_raw = true;
                    }
                }
                if (has_raw) {
                    return Math.max(0, sum);
                }
                var fc = this.layout_custom_fc(config);
                return Math.max(0, this.layout_custom_css_vert_space((fc.item_bg_color_style || '') + (fc.item_style || '')));
            },
            // 滑动容器高度：纵向 = (画布高+数据上下间距)×行数 + 行间距；横向 = 单条高度
            layout_custom_roll_style(config) {
                config = config || {};
                var dir = String(config.data_source_direction || '');
                var active = this.layout_custom_active_config(config);
                var w = parseInt(active.canvas_width, 10) || 390;
                var h = parseInt(active.canvas_height, 10);
                if (w <= 0) { w = 390; }
                if (isNaN(h) || h < 0) { h = 100; }
                var scale = this.layout_custom_render_width() / w;
                var canvas_h = Math.max(0, Math.round(h * scale * 100) / 100);
                var item_h = canvas_h + this.layout_custom_item_vert_space(config);
                if (dir === 'horizontal') {
                    return 'width:100%;height:' + item_h + 'px;';
                }
                var col = this.layout_custom_ds_col(config);
                var rows = this.layout_custom_ds_rows(config);
                var show = Math.min(col, Math.max(1, rows.length));
                var gap = this.layout_custom_gap(config, 'row');
                // 对齐 DIY：一屏刚好放下 show 条（含行间距）
                var swiper_h = item_h * show + gap * Math.max(0, show - 1);
                return 'width:100%;height:' + swiper_h + 'px;';
            },
            // 自定义数据项样式
            layout_custom_ds_item_style(config) {
                var fc = this.layout_custom_fc(config);
                // 不加 width，避免覆盖网格多列的 calc 宽度
                return 'position:relative;box-sizing:border-box;' + (fc.item_bg_color_style || '') + (fc.item_style || '');
            },
            // 自定义数据内容区样式
            layout_custom_ds_content_style(config) {
                var fc = this.layout_custom_fc(config);
                return 'position:relative;box-sizing:border-box;' + (fc.content_bg_color_style || '') + (fc.content_style || '');
            },
            // 自定义数据网格样式
            layout_custom_ds_grid_style(config) {
                var rows = this.layout_custom_ds_rows(config);
                if (rows.length <= 1 && !(config && config.data_source && String(config.data_source_is_loop) !== '0' && rows[0] && (rows[0].data || rows[0].id))) {
                    return 'width:100%;';
                }
                var col_gap = this.layout_custom_gap(config, 'column');
                var row_gap = this.layout_custom_gap(config, 'row');
                var dir = String((config && config.data_source_direction) || 'vertical');
                var gap_css = 'gap:' + row_gap + 'px ' + col_gap + 'px;';
                if (dir === 'vertical-scroll') {
                    gap_css = 'row-gap:' + row_gap + 'px;';
                } else if (dir === 'horizontal') {
                    gap_css = 'column-gap:' + col_gap + 'px;';
                }
                return 'display:flex;flex-wrap:wrap;' + gap_css + 'width:100%;box-sizing:border-box;';
            },
            // 自定义每屏列/行数
            layout_custom_ds_col(config) {
                config = config || {};
                // 纵向展示/横向滑动=列；纵向滑动=行；uniapp 按小屏；兼容旧单字段
                var col = parseInt(config.data_source_carousel_col_sm, 10);
                if (!(col >= 1 && col <= 4)) {
                    col = parseInt(config.data_source_carousel_col, 10) || 1;
                }
                return Math.max(1, Math.min(4, col));
            },
            // 自定义数据单元格样式
            layout_custom_ds_cell_style(config) {
                config = config || {};
                var ds = config.data_source || '';
                var loop = !(String(config.data_source_is_loop) === '0');
                var col = this.layout_custom_ds_col(config);
                var rows = this.layout_custom_ds_rows(config);
                var item = this.layout_custom_ds_item_style(config);
                if (!ds || !loop || rows.length <= 1) {
                    return 'width:100%;' + item;
                }
                var gap = this.layout_custom_gap(config, 'column');
                // width 放最后，避免被其它样式覆盖
                return item + 'width:calc((100% - ' + ((col - 1) * gap) + 'px) / ' + col + ');';
            },
            // 嵌套列表字段取值
            layout_custom_nested_list(obj, path) {
                if (!obj || path == null || path === '') {
                    return [];
                }
                var keys = String(path).split('.');
                var cur = obj;
                for (var i = 0; i < keys.length; i++) {
                    if (cur == null || typeof cur !== 'object') {
                        return [];
                    }
                    cur = cur[keys[i]];
                }
                return Array.isArray(cur) ? cur : [];
            },
            // 编组绑定的嵌套数据行（对齐 web LayoutCustomGroupNestedRows）
            layout_custom_group_nested_rows(cel, dsrow, config) {
                var src = this.layout_custom_ds_row_data(dsrow, config);
                var cd = (cel && cel.com_data) || {};
                var fid = this.layout_custom_field_id(cd.data_source_field);
                if (fid) {
                    var list = this.layout_custom_nested_list(src, fid);
                    if (!list.length && dsrow) {
                        list = this.layout_custom_nested_list(dsrow, fid);
                        if (!list.length && dsrow.data) {
                            list = this.layout_custom_nested_list(dsrow.data, fid);
                        }
                    }
                    var out = [];
                    for (var i = 0; i < list.length; i++) {
                        var row = list[i];
                        if (row == null) {
                            continue;
                        }
                        if (typeof row !== 'object') {
                            out.push({ value: row, images: row, cover: row, title: String(row) });
                        } else {
                            out.push(this.layout_custom_ds_row_data(row, config));
                        }
                    }
                    return out;
                }
                var use_parent = !(cd.is_use_parent_data === '0' || cd.is_use_parent_data === 0);
                if (use_parent && src && typeof src === 'object') {
                    return [src];
                }
                return [];
            },
            // 渲染用：无嵌套时仍出一格模板
            layout_custom_group_render_rows(cel, dsrow, config) {
                var rows = this.layout_custom_group_nested_rows(cel, dsrow, config);
                return rows.length ? rows : [{}];
            },
            // 编组绑定的嵌套数据行
            layout_custom_group_source_row(cel, dsrow, config) {
                var rows = this.layout_custom_group_nested_rows(cel, dsrow, config);
                return rows.length ? rows[0] : {};
            },
            // 编组铺满方向
            layout_custom_group_dir(cel) {
                var cd = (cel && cel.com_data) || {};
                return String(cd.data_source_direction || 'vertical');
            },
            // 编组每屏列/行数
            layout_custom_group_col(cel) {
                var cd = (cel && cel.com_data) || {};
                return Math.max(1, Math.min(4, parseInt(cd.data_source_carousel_col, 10) || 1));
            },
            // 编组是否开启滚动条
            layout_custom_group_scroll_on(cel) {
                var cd = (cel && cel.com_data) || {};
                return cd.is_scroll_bar === '1' || cd.is_scroll_bar === 1;
            },
            // 编组是否横向滚动条模式
            layout_custom_group_is_h_scroll(cel) {
                // 兼容旧：仅滚动条+横向；滑动方向优先走轮播
                return !this.layout_custom_group_is_scroll_dir(cel) && this.layout_custom_group_scroll_on(cel) && this.layout_custom_group_dir(cel) === 'horizontal';
            },
            // 编组是否滑动方向（轮播）
            layout_custom_group_is_scroll_dir(cel) {
                var dir = this.layout_custom_group_dir(cel);
                return dir === 'horizontal' || dir === 'vertical-scroll';
            },
            // 编组播放/指示器字段包成假 config，复用外层自定义指示器方法
            layout_custom_group_roll_config(cel) {
                var cd = (cel && cel.com_data) || {};
                return {
                    is_roll: cd.is_roll,
                    interval_time: cd.interval_time,
                    rolling_fashion: cd.rolling_fashion,
                    data_source_direction: cd.data_source_direction,
                    data_source_carousel_col: cd.data_source_carousel_col,
                    carousel_nav_style: cd.carousel_nav_style,
                    carousel_nav_position: cd.carousel_nav_position,
                    carousel_nav_inset: cd.carousel_nav_inset,
                    carousel_nav_color: cd.carousel_nav_color,
                    carousel_nav_active_color: cd.carousel_nav_active_color,
                    carousel_nav_text_color: cd.carousel_nav_text_color,
                    carousel_nav_text_active_color: cd.carousel_nav_text_active_color,
                    carousel_nav_size: cd.carousel_nav_size,
                    carousel_nav_width: cd.carousel_nav_width,
                    carousel_nav_height: cd.carousel_nav_height,
                    carousel_nav_gap: cd.carousel_nav_gap,
                    carousel_nav_radius: cd.carousel_nav_radius,
                    carousel_nav_pad: cd.carousel_nav_pad,
                    carousel_nav_border_width: cd.carousel_nav_border_width,
                    carousel_nav_border_color: cd.carousel_nav_border_color,
                    carousel_nav_font_size: cd.carousel_nav_font_size,
                    carousel_nav_font_active_size: cd.carousel_nav_font_active_size,
                    indicator_is_show: cd.indicator_is_show,
                    frontend_config: cd.frontend_config || {}
                };
            },
            // 编组是否自动播放
            layout_custom_group_is_roll(cel) {
                return this.layout_custom_is_roll(this.layout_custom_group_roll_config(cel));
            },
            // 编组轮播间隔秒
            layout_custom_group_roll_interval(cel) {
                return this.layout_custom_roll_interval(this.layout_custom_group_roll_config(cel));
            },
            // 编组是否显示指示器
            layout_custom_group_indicator_show(cel, rows) {
                // 不要复用外层 layout_custom_indicator_show（它按模块 data_source 行数算页，编组会永远为 false）
                if (this.layout_custom_group_nav_style(cel) === 'none') {
                    return false;
                }
                rows = rows || [];
                var col = Math.max(1, this.layout_custom_group_col(cel));
                return rows.length > 1 && Math.ceil(rows.length / col) > 1;
            },
            // 编组是否切屏滚动
            layout_custom_group_roll_is_cut(cel) {
                return String(((cel && cel.com_data) || {}).rolling_fashion || '') === 'cut-screen';
            },
            // 对齐 DIY：切屏按列切页；平移每条一页
            layout_custom_group_roll_slides(cel, dsrow, config) {
                var rows = this.layout_custom_group_render_rows(cel, dsrow, config);
                var col = Math.max(1, this.layout_custom_group_col(cel));
                if (this.layout_custom_group_roll_is_cut(cel)) {
                    var pages = [];
                    for (var i = 0; i < rows.length; i += col) {
                        pages.push({ items: rows.slice(i, i + col) });
                    }
                    return pages.length ? pages : [{ items: [{}] }];
                }
                var slides = [];
                for (var j = 0; j < rows.length; j++) {
                    slides.push({ items: [rows[j]] });
                }
                return slides.length ? slides : [{ items: [{}] }];
            },
            // 编组轮播一屏显示数
            layout_custom_group_roll_display(cel) {
                return this.layout_custom_group_roll_is_cut(cel) ? 1 : this.layout_custom_group_col(cel);
            },
            // 编组轮播页样式
            layout_custom_group_roll_page_style(cel) {
                if (!this.layout_custom_group_roll_is_cut(cel)) {
                    return 'width:100%;height:100%;box-sizing:border-box;';
                }
                var dir = this.layout_custom_group_dir(cel);
                var col_gap = this.layout_custom_group_gap(cel, 'column');
                var row_gap = this.layout_custom_group_gap(cel, 'row');
                if (dir === 'vertical-scroll') {
                    return 'display:flex;flex-direction:column;width:100%;height:100%;box-sizing:border-box;row-gap:' + row_gap + 'px;';
                }
                return 'display:flex;flex-direction:row;flex-wrap:nowrap;width:100%;height:100%;box-sizing:border-box;column-gap:' + col_gap + 'px;';
            },
            // 编组轮播单元格样式
            layout_custom_group_page_cell_style(cel, config, gri) {
                if (this.layout_custom_group_roll_is_cut(cel)) {
                    var dir = this.layout_custom_group_dir(cel);
                    var col = Math.max(1, this.layout_custom_group_col(cel));
                    var gap = this.layout_custom_group_gap(cel, 'column');
                    if (dir === 'horizontal') {
                        return 'width:calc((100% - ' + ((col - 1) * gap) + 'px) / ' + col + ');flex:0 0 auto;box-sizing:border-box;position:relative;';
                    }
                    return 'width:100%;flex:0 0 auto;box-sizing:border-box;position:relative;';
                }
                return this.layout_custom_group_cell_style(cel, config, gri || 0);
            },
            // 编组轮播容器样式
            layout_custom_group_roll_style(cel, moduleConfig) {
                var cd = (cel && cel.com_data) || {};
                var dir = this.layout_custom_group_dir(cel);
                var tpl = this.layout_custom_group_config(cel);
                var scale = this.layout_custom_group_scale(cel, moduleConfig);
                var item_h = Math.max(1, Math.round(tpl.canvas_height * scale * 100) / 100);
                if (dir === 'horizontal') {
                    return 'width:100%;height:' + item_h + 'px;';
                }
                var col = this.layout_custom_group_col(cel);
                var gap = this.layout_custom_group_gap(cel, 'row');
                var show = Math.max(1, col);
                return 'width:100%;height:' + (item_h * show + gap * Math.max(0, show - 1)) + 'px;';
            },
            // 编组轮播状态键
            layout_custom_group_roll_key(index, indexchn, indexlay, cel, dsri) {
                return [index, indexchn, indexlay, 'g', (cel && cel.id) || '', dsri == null ? '' : dsri].join('-');
            },
            // 编组轮播当前页
            layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) {
                var key = this.layout_custom_group_roll_key(index, indexchn, indexlay, cel, dsri);
                var v = this.custom_roll_pos[key];
                return (typeof v === 'number' && v >= 0) ? v : 0;
            },
            // 编组轮播页变更
            layout_custom_group_roll_change(index, indexchn, indexlay, cel, dsri, e) {
                var key = this.layout_custom_group_roll_key(index, indexchn, indexlay, cel, dsri);
                var cur = (e && e.detail && typeof e.detail.current === 'number') ? e.detail.current : 0;
                var page = 0;
                if (this.layout_custom_group_roll_is_cut(cel)) {
                    page = cur;
                } else {
                    var col = Math.max(1, this.layout_custom_group_col(cel));
                    page = Math.floor(cur / col);
                }
                if (page < 0) {
                    page = 0;
                }
                this.$set(this.custom_roll_pos, key, page);
            },
            // 编组指示器页索引
            layout_custom_group_indicator_pages(cel, rows) {
                rows = rows || [];
                var col = Math.max(1, this.layout_custom_group_col(cel));
                var n = Math.max(1, Math.ceil(rows.length / col));
                var arr = [];
                for (var i = 0; i < n; i++) {
                    arr.push(i);
                }
                return arr;
            },
            // 编组指示器样式
            layout_custom_group_nav_style(cel) {
                return this.layout_custom_nav_style(this.layout_custom_group_roll_config(cel));
            },
            // 编组指示器位置
            layout_custom_group_nav_pos(cel) {
                return this.layout_custom_nav_pos(this.layout_custom_group_roll_config(cel));
            },
            // 编组指示器是否侧边
            layout_custom_group_nav_side(cel) {
                return this.layout_custom_nav_side(this.layout_custom_group_roll_config(cel));
            },
            // 编组指示器容器样式
            layout_custom_group_nav_box_style(cel) {
                return this.layout_custom_nav_box_style(this.layout_custom_group_roll_config(cel));
            },
            // 编组进度条指示器样式
            layout_custom_group_progress_style(cel) {
                return this.layout_custom_progress_style(this.layout_custom_group_roll_config(cel));
            },
            // 编组行列间距
            layout_custom_group_gap(cel, which) {
                var fc = ((cel && cel.com_data) || {}).frontend_config || {};
                var key = which === 'row' ? 'row_gap' : 'column_gap';
                return Math.max(0, parseInt(fc[key], 10) || 0);
            },
            // 编组内容区样式
            layout_custom_group_content_style(cel) {
                var fc = ((cel && cel.com_data) || {}).frontend_config || {};
                var style = 'position:relative;width:100%;height:100%;box-sizing:border-box;';
                if (this.layout_custom_group_is_scroll_dir(cel)) {
                    // 轮播指示器/箭头不要被裁切
                    style += 'overflow:visible;';
                } else if (this.layout_custom_group_is_h_scroll(cel)) {
                    style += 'overflow:hidden;';
                } else if (this.layout_custom_group_scroll_on(cel)) {
                    style += 'overflow-x:hidden;overflow-y:auto;';
                } else {
                    style += 'overflow:hidden;';
                }
                return style + (fc.content_bg_color_style || '') + (fc.content_style || '');
            },
            // 编组网格样式
            layout_custom_group_grid_style(cel) {
                var dir = this.layout_custom_group_dir(cel);
                var col_gap = this.layout_custom_group_gap(cel, 'column');
                var row_gap = this.layout_custom_group_gap(cel, 'row');
                if (dir === 'horizontal') {
                    // 横滑：nowrap + inline-block 单元格，宽度按编组可视宽算死
                    return 'display:block;white-space:nowrap;box-sizing:border-box;height:100%;';
                }
                if (dir === 'vertical-scroll') {
                    return 'display:flex;flex-wrap:nowrap;flex-direction:column;width:100%;box-sizing:border-box;row-gap:' + row_gap + 'px;';
                }
                return 'display:flex;flex-wrap:wrap;flex-direction:row;width:100%;box-sizing:border-box;column-gap:' + col_gap + 'px;row-gap:' + row_gap + 'px;';
            },
            // 编组单元格样式
            layout_custom_group_cell_style(cel, config, index) {
                var dir = this.layout_custom_group_dir(cel);
                var col = this.layout_custom_group_col(cel);
                var gap = this.layout_custom_group_gap(cel, 'column');
                var cd = (cel && cel.com_data) || {};
                if (dir === 'horizontal') {
                    var active = this.layout_custom_active_config(config);
                    var canvas_w = parseInt(active.canvas_width, 10) || 390;
                    var gw = parseFloat(cd.com_width) || 200;
                    var scale = this.layout_custom_render_width() / canvas_w;
                    var group_px = Math.max(1, gw * scale);
                    var cell_w = Math.max(1, (group_px - (col - 1) * gap) / col);
                    var css = 'display:inline-block;vertical-align:top;white-space:normal;width:' + cell_w + 'px;box-sizing:border-box;position:relative;';
                    if (gap > 0) {
                        css += 'margin-right:' + gap + 'px;';
                    }
                    return css;
                }
                if (dir === 'vertical') {
                    return 'width:calc((100% - ' + ((col - 1) * gap) + 'px) / ' + col + ');box-sizing:border-box;position:relative;';
                }
                return 'width:100%;flex:0 0 auto;box-sizing:border-box;position:relative;';
            },
            // 编组单项样式
            layout_custom_group_item_style(cel) {
                var fc = ((cel && cel.com_data) || {}).frontend_config || {};
                var tpl = this.layout_custom_group_config(cel);
                return 'position:relative;width:100%;aspect-ratio:' + tpl.canvas_width + ' / ' + tpl.canvas_height + ';box-sizing:border-box;overflow:hidden;' + (fc.item_bg_color_style || '') + (fc.item_style || '');
            },
            // 编组内层样式
            layout_custom_group_inner_style(cel) {
                var fc = ((cel && cel.com_data) || {}).frontend_config || {};
                var overflow = this.layout_custom_group_is_scroll_dir(cel) ? 'overflow:visible;' : 'overflow:hidden;';
                return 'position:relative;width:100%;height:100%;box-sizing:border-box;' + overflow + (fc.bg_color_style || '') + (fc.style || '');
            },
            // 自定义文本内容
            layout_custom_el_text(cel, dsrow, config) {
                var cd = (cel && cel.com_data) || {};
                var txt = cd.text_title || '';
                var src = this.layout_custom_ds_row_data(dsrow, config);
                var field = cd.data_source_field;
                var ids = [];
                if (field && typeof field === 'object' && Array.isArray(field.id)) {
                    ids = field.id;
                } else {
                    var one = this.layout_custom_field_id(field);
                    if (one) {
                        ids = [one];
                    }
                }
                if (src && ids.length) {
                    var parts = [];
                    for (var i = 0; i < ids.length; i++) {
                        parts.push(this.layout_custom_nested_get(src, ids[i]));
                    }
                    var bound = parts.join('');
                    if (bound) {
                        return bound;
                    }
                }
                return txt;
            },
            // 自定义文本是否富文本
            layout_custom_el_text_is_rich(cel) {
                var cd = (cel && cel.com_data) || {};
                return cd.text_is_rich === '1' || cd.text_is_rich === 1;
            },
            // 自定义画布样式
            layout_custom_canvas_style(config) {
                config = config || {};
                var w = parseInt(config.canvas_width, 10) || 390;
                var h = parseInt(config.canvas_height, 10);
                if (w <= 0) { w = 390; }
                if (isNaN(h) || h < 0) { h = 100; }
                // 按画布实测宽显式算高度；允许设计高为 0
                var scale = this.layout_custom_render_width() / w;
                var real_h = Math.max(0, Math.round(h * scale * 100) / 100);
                return 'position:relative;width:100%;height:' + real_h + 'px;overflow:hidden;';
            },

            // 自定义元素 class
            layout_custom_el_class(cel) {
                cel = cel || {};
                var cd = cel.com_data || {};
                var key = cel.key || 'text';
                var anim = String(cd.animation || '').replace(/[^a-z0-9\-]/gi, '');
                // 与 DIY 一致：无限循环用 xxx-infinite 类名
                if (anim && String(cd.animation_count || '') === 'infinite') {
                    anim = anim + '-infinite';
                }
                return 'module-custom-el-' + key + (anim ? (' ' + anim) : '');
            },

            // 编组子组件列表
            layout_custom_group_list(cel) {
                var cd = (cel && cel.com_data) || {};
                return Array.isArray(cd.custom_list) ? cd.custom_list : [];
            },

            // 编组配置
            layout_custom_group_config(cel) {
                var cd = (cel && cel.com_data) || {};
                // 对齐 web LayoutCustomGroupDesignWidth：多列时子元素按单格设计宽定位
                var w = Math.max(10, parseFloat(cd.com_width) || 200);
                var dir = String(cd.data_source_direction || 'vertical');
                var col = Math.max(1, Math.min(4, parseInt(cd.data_source_carousel_col, 10) || 1));
                var fid = this.layout_custom_field_id(cd.data_source_field);
                var use_parent = !(cd.is_use_parent_data === '0' || cd.is_use_parent_data === 0);
                if (dir !== 'vertical-scroll' && col > 1 && (fid || use_parent)) {
                    w = Math.max(10, Math.floor(w / col));
                }
                return {
                    canvas_width: w,
                    canvas_height: Math.max(1, parseFloat(cd.custom_height) || parseFloat(cd.com_height) || 160),
                    custom_list: Array.isArray(cd.custom_list) ? cd.custom_list : []
                };
            },

            // 编组内字号/描边等缩放：对齐 DIY model-custom-group
            // scale = (编组渲染宽 - 列间距) / 编组设计宽，不用模块画布宽当设计宽
            layout_custom_group_scale(cel, moduleConfig) {
                var cd = (cel && cel.com_data) || {};
                var active = this.layout_custom_active_config(moduleConfig || {});
                var canvas_w = parseInt(active.canvas_width, 10) || 390;
                if (canvas_w <= 0) {
                    canvas_w = 390;
                }
                var parent_scale = this.layout_custom_render_width() / canvas_w;
                var gw = Math.max(1, parseFloat(cd.com_width) || 200);
                var old_width = gw * parent_scale;
                var col = this.layout_custom_group_col(cel);
                var dir = this.layout_custom_group_dir(cel);
                var gap = this.layout_custom_group_gap(cel, 'column');
                var data_spacing = (dir === 'vertical' || dir === 'horizontal') ? gap * Math.max(0, col - 1) : 0;
                var width = Math.max(1, old_width - data_spacing);
                var scale = width / gw;
                return scale > 0 ? scale : parent_scale;
            },

            // 供 text/icon/img 等 layout_custom_unit 使用（定位仍走 group_config）
            layout_custom_group_unit_config(cel, moduleConfig) {
                var scale = this.layout_custom_group_scale(cel, moduleConfig);
                var rw = Math.max(1, this.layout_custom_render_width());
                return {
                    canvas_width: Math.max(1, rw / Math.max(scale, 0.0001)),
                    canvas_height: 100,
                    custom_list: []
                };
            },

            // 编组子组件定位样式
            layout_custom_group_child_style(gcel, groupCel, index) {
                return this.layout_custom_el_style(gcel, this.layout_custom_group_config(groupCel), index);
            },

            // 自定义元素定位样式
            layout_custom_el_style(cel, config, index) {
                cel = cel || {};
                config = config || {};
                var w = parseInt(config.canvas_width, 10) || 390;
                var h = parseInt(config.canvas_height, 10);
                if (isNaN(h) || h < 0) { h = 100; }
                var cd = cel.com_data || {};
                var loc = cel.location || {};
                var x = parseFloat(loc.x) || 0;
                var y = parseFloat(loc.y) || 0;
                var ew = parseFloat(cd.com_width) || (cel.key == 'img' ? 50 : 150);
                var eh = parseFloat(cd.com_height) || (cel.key == 'img' ? 50 : 24);
                var list = config.custom_list || [];
                var z = Math.max(0, list.length - 1 - (index || 0));
                // 高度为 0 时避免除零，元素收拢到顶部不可见区域
                if (h <= 0) {
                    return 'position:absolute;left:' + ((x / w) * 100) + '%;top:0;width:' + ((ew / w) * 100) + '%;height:0;z-index:' + z + ';box-sizing:border-box;overflow:hidden;';
                }
                return 'position:absolute;left:' + ((x / w) * 100) + '%;top:' + ((y / h) * 100) + '%;width:' + ((ew / w) * 100) + '%;height:' + ((eh / h) * 100) + '%;z-index:' + z + ';box-sizing:border-box;';
            },

            // 自定义图片地址
            layout_custom_el_img(cel, dsrow, config) {
                var cd = (cel && cel.com_data) || {};
                var img = '';
                if (cd.img && cd.img[0] && cd.img[0].url) {
                    img = cd.img[0].url;
                } else {
                    img = cd.images || '';
                }
                if (!img) {
                    var src = this.layout_custom_ds_row_data(dsrow, config);
                    var fid = this.layout_custom_field_id(cd.data_source_field);
                    if (fid) {
                        img = this.layout_custom_nested_get(src, fid);
                    }
                }
                return img;
            },

            // 自定义图片容器样式
            layout_custom_el_img_wrap_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var radius = parseInt(cd.img_radius, 10) || 0;
                var rotate = parseInt(cd.img_rotate, 10) || 0;
                var css = 'box-sizing:border-box;width:100%;height:100%;overflow:hidden;';
                if (rotate) {
                    css += 'transform:rotate(' + rotate + 'deg);transform-origin:center center;';
                }
                if (cd.img_border_show == '1' || cd.img_border_show === 1) {
                    var br = (cd.img_border_radius == null) ? radius : (parseInt(cd.img_border_radius, 10) || 0);
                    css += 'border:' + this.layout_custom_unit(Math.max(1, parseInt(cd.img_border_width, 10) || 1), dw) + ' ' + (cd.img_border_style || 'solid') + ' ' + (cd.img_border_color || '#333') + ';border-radius:' + this.layout_custom_unit(br, dw) + ';';
                } else if (radius > 0) {
                    css += 'border-radius:' + this.layout_custom_unit(radius, dw) + ';';
                }
                return css;
            },

            // 自定义图片圆角样式
            layout_custom_el_img_radius_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var radius = parseInt(cd.img_radius, 10) || 0;
                return 'border-radius:' + this.layout_custom_unit(radius, dw) + ';';
            },

            // 自定义文本样式
            layout_custom_el_text_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var size = parseInt(cd.text_size, 10) || 14;
                var color = cd.text_color || '#333333';
                var style = cd.text_style || ((cd.text_weight == '1' || cd.text_weight === 1) ? 'bold' : 'normal');
                var weight = (style === 'bold') ? '700' : '400';
                var italic = (style === 'italic') ? 'italic' : 'normal';
                var lh = parseInt(cd.text_line_height, 10) || size;
                var align = cd.text_align || 'left';
                var pad = parseInt(cd.text_padding, 10) || 0;
                var rotate = parseInt(cd.text_rotate, 10) || 0;
                var clamp = parseInt(cd.text_clamp, 10) || 0;
                var css = 'display:block;box-sizing:border-box;width:100%;height:100%;font-size:' + this.layout_custom_unit(size, dw) + ';color:' + color + ';font-weight:' + weight + ';font-style:' + italic + ';line-height:' + this.layout_custom_unit(lh, dw) + ';text-align:' + align + ';padding:' + this.layout_custom_unit(pad, dw) + ';';
                if (cd.text_bg) {
                    css += 'background:' + cd.text_bg + ';';
                }
                if (parseInt(cd.text_radius, 10) > 0) {
                    css += 'border-radius:' + this.layout_custom_unit(parseInt(cd.text_radius, 10) || 0, dw) + ';';
                }
                if (rotate) {
                    css += 'transform:rotate(' + rotate + 'deg);transform-origin:center center;';
                }
                if (cd.text_border_show == '1' || cd.text_border_show === 1) {
                    css += 'border:' + this.layout_custom_unit(Math.max(1, parseInt(cd.text_border_width, 10) || 1), dw) + ' ' + (cd.text_border_style || 'solid') + ' ' + (cd.text_border_color || '#333') + ';';
                }
                if (clamp > 0) {
                    css += 'overflow:hidden;display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:' + clamp + ';word-break:break-word;';
                } else {
                    css += 'overflow:hidden;word-break:break-word;';
                }
                return css;
            },

            // 自定义线条样式
            layout_custom_el_line_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var color = cd.line_color || '#333333';
                var style = cd.line_style || 'solid';
                var dir = (cd.line_dir === 'v') ? 'v' : 'h';
                var thick = parseInt(cd.line_thick, 10);
                if (!thick || thick <= 0) {
                    thick = dir === 'v' ? (parseInt(cd.com_width, 10) || 2) : (parseInt(cd.com_height, 10) || 2);
                }
                if (style === 'solid') {
                    return 'width:100%;height:100%;background:' + color + ';';
                }
                if (dir === 'v') {
                    return 'width:0;height:100%;border-left:' + this.layout_custom_unit(thick, dw) + ' ' + style + ' ' + color + ';background:transparent;box-sizing:border-box;';
                }
                return 'width:100%;height:0;border-top:' + this.layout_custom_unit(thick, dw) + ' ' + style + ' ' + color + ';background:transparent;box-sizing:border-box;';
            },

            // 自定义图标名
            layout_custom_el_icon_name(cel) {
                var cd = (cel && cel.com_data) || {};
                return String(cd.icon || 'star').replace(/^icon-/, '');
            },

            // 自定义图标颜色
            layout_custom_el_icon_color(cel) {
                var cd = (cel && cel.com_data) || {};
                return cd.icon_color || '#333333';
            },

            // 自定义图标尺寸
            layout_custom_el_icon_size(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var size = parseInt(cd.icon_size, 10);
                if (!size || size <= 0) {
                    var w = parseFloat(cd.com_width) || 40;
                    var h = parseFloat(cd.com_height) || 40;
                    size = Math.max(12, Math.min(w, h) - 4);
                }
                return this.layout_custom_unit(size, dw);
            },

            // 自定义图标容器样式
            layout_custom_el_icon_wrap_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var align = cd.icon_align || 'center';
                var justify = (align === 'left') ? 'flex-start' : ((align === 'right') ? 'flex-end' : 'center');
                var pad = parseInt(cd.icon_padding, 10) || 0;
                var rotate = parseInt(cd.icon_rotate, 10) || 0;
                var css = 'box-sizing:border-box;width:100%;height:100%;display:flex;align-items:center;justify-content:' + justify + ';padding:' + this.layout_custom_unit(pad, dw) + ';';
                if (cd.icon_bg) {
                    css += 'background:' + cd.icon_bg + ';';
                }
                if (parseInt(cd.icon_radius, 10) > 0) {
                    css += 'border-radius:' + this.layout_custom_unit(parseInt(cd.icon_radius, 10) || 0, dw) + ';';
                }
                if (rotate) {
                    css += 'transform:rotate(' + rotate + 'deg);transform-origin:center center;';
                }
                if (cd.icon_border_show == '1' || cd.icon_border_show === 1) {
                    css += 'border:' + this.layout_custom_unit(Math.max(1, parseInt(cd.icon_border_width, 10) || 1), dw) + ' ' + (cd.icon_border_style || 'solid') + ' ' + (cd.icon_border_color || '#333') + ';';
                }
                return css;
            },

            // 自定义面板样式
            layout_custom_el_panel_style(cel, config) {
                var cd = (cel && cel.com_data) || {};
                var dw = (config && config.canvas_width) || 390;
                var css = 'width:100%;height:100%;box-sizing:border-box;';
                if (cd.panel_bg) {
                    css += 'background-color:' + cd.panel_bg + ';';
                }
                if (cd.panel_bg_img) {
                    css += 'background-image:url(' + cd.panel_bg_img + ');';
                    var mode_map = { cover: '4', contain: '2', stretch: '0', repeat: '3', center: '2', top: '0', bottom: '1' };
                    var mode = String(cd.panel_bg_mode == null ? '4' : cd.panel_bg_mode);
                    if (mode_map[mode] != null) { mode = mode_map[mode]; }
                    if (['0', '1', '2', '3', '4'].indexOf(mode) === -1) { mode = '4'; }
                    if (mode === '1') {
                        css += 'background-repeat:no-repeat;background-position:bottom;background-size:100% auto;';
                    } else if (mode === '2') {
                        css += 'background-repeat:no-repeat;background-position:center;background-size:100% auto;';
                    } else if (mode === '3') {
                        css += 'background-repeat:repeat;background-position:0 0;background-size:auto;';
                    } else if (mode === '4') {
                        css += 'background-repeat:no-repeat;background-size:cover;background-position:center;';
                    } else {
                        css += 'background-repeat:no-repeat;background-position:top;background-size:100% auto;';
                    }
                }
                if (parseInt(cd.panel_radius, 10) > 0) {
                    css += 'border-radius:' + this.layout_custom_unit(parseInt(cd.panel_radius, 10) || 0, dw) + ';';
                }
                if (parseInt(cd.panel_rotate, 10)) {
                    css += 'transform:rotate(' + (parseInt(cd.panel_rotate, 10) || 0) + 'deg);transform-origin:center center;';
                }
                if (cd.panel_border_show == '1' || cd.panel_border_show === 1) {
                    css += 'border:' + this.layout_custom_unit(Math.max(1, parseInt(cd.panel_border_width, 10) || 1), dw) + ' ' + (cd.panel_border_style || 'solid') + ' ' + (cd.panel_border_color || '#333') + ';';
                }
                return css;
            },

            // 自定义元素跳转地址
            layout_custom_el_url(cel, dsrow, config) {
                var cd = (cel && cel.com_data) || {};
                var url = '';
                if (cd.link && typeof cd.link === 'object') {
                    url = cd.link.url || cd.link.value || '';
                } else {
                    url = cd.url || '';
                }
                if (!url) {
                    var src = this.layout_custom_ds_row_data(dsrow, config);
                    var fid = this.layout_custom_field_id(cd.data_source_link_field);
                    if (fid) {
                        url = this.layout_custom_nested_get(src, fid);
                    }
                }
                return url;
            },

            // 魔方格子本身有尺寸：铺满→aspectFill，否则 aspectFit（对齐 Web object-fit）
            layout_magic_cube_image_mode(media_fixed) {
                var f = this.layout_media_flags(media_fixed);
                if (f.is_cover) {
                    return 'aspectFill';
                }
                return 'aspectFit';
            },

            // 魔方图片的铺满 class
            layout_magic_cube_image_class(media_fixed) {
                media_fixed = media_fixed || {};
                return (String(media_fixed.media_ent || '') + ' image').replace(/\s+/g, ' ').trim();
            },

            // 数据魔方里的商品/文章，沿用模块的常规、左图右文、滚动
            layout_data_magic_list_config(item, kind) {
                item = item || {};
                var style = (kind == 'article' ? item.article_show_style : item.goods_show_style) || 'routine';
                var saved = item.cell_view && item.cell_view.config;
                if (saved && typeof saved === 'object') {
                    var cfg = Object.assign({}, saved);
                    cfg.view_list_show_style = style || cfg.view_list_show_style || 'routine';
                    if (!cfg.frontend_config) {
                        cfg.frontend_config = {};
                    }
                        if (!cfg.view_list_show_style_value_arr) {
                        cfg.view_list_show_style_value_arr = { item_width: 200, item_margin: 20, is_auto_play: 0, is_nav_dot: 0 };
                    }
                    return cfg;
                }
                var media = { media_container_ent: '', media_container_style: '', media_ent: '' };
                var right = '';
                if (style == 'leftright') {
                    media.media_container_style = 'width:72px;height:72px;';
                    right = 'margin-left:10px;width:calc(100% - 82px);';
                }
                return {
                    view_list_show_style: style,
                    goods_title_line: 2,
                    goods_price_align: 'left',
                    goods_title_align: 'left',
                    article_is_show_cover: 1,
                    article_is_show_time: 1,
                    article_title_line: 2,
                    view_list_show_style_value_arr: { item_width: 200, item_margin: 20, is_auto_play: 0, is_nav_dot: 0 },
                    frontend_config: {
                        list_ent: 'module-list-sm-1 module-list-md-2 module-list-lg-2',
                        item_style: '',
                        item_info_style: '',
                        item_info_bg_image_style: '',
                        item_right_style: right,
                        nav_dot_ent: 'slides-rolling-not-dot',
                        media_fixed: media
                    }
                };
            },

            // 数据魔方格子里内容区已保存的样式
            layout_data_magic_module_style(item) {
                return (item && item.cell_view && item.cell_view.module_style) || '';
            },

            // 数据魔方图片、视频的铺满配置，没单独设就默认铺满
            layout_data_magic_media(item, config) {
                var type = (item && item.data_type) || 'images';
                var media = item && item.cell_view && item.cell_view.media;
                if (type == 'images' || type == 'video') {
                    var style = (item && item.cell_style && item.cell_style[type]) || null;
                    var prefix = type == 'video' ? 'style_dmc_video_' : 'style_dmc_img_';
                    var flags = ['width', 'height', 'auto', 'cover'];
                    var explicit = false;
                    if (style) {
                        for (var i = 0; i < flags.length; i++) {
                            if (style[prefix + 'is_' + flags[i]] !== undefined && style[prefix + 'is_' + flags[i]] !== '') {
                                explicit = true;
                                break;
                            }
                        }
                    }
                    if (!explicit) {
                        return {
                            media_container_ent: 'module-fixed-doc module-fixed-doc-ent-auto',
                            media_container_style: (media && media.media_container_style) || '',
                            media_ent: 'module-fixed-doc-ent-width module-fixed-doc-ent-height module-fixed-doc-ent-auto module-fixed-doc-ent-cover'
                        };
                    }
                }
                if (media && (media.media_ent || media.media_container_style || media.media_container_ent)) {
                    return media;
                }
                return this.layout_media_fixed(config);
            },

            // 数据魔方视频是铺满还是完整显示
            layout_data_magic_video_fit(item, config) {
                var f = this.layout_media_flags(this.layout_data_magic_media(item, config));
                return (f.is_cover || f.is_height) ? 'cover' : 'contain';
            },

            // 数据魔方视频铺满时加的 class
            layout_data_magic_video_class(item, config) {
                var f = this.layout_media_flags(this.layout_data_magic_media(item, config));
                var cls = 'data-magic-video';
                if (f.is_width || f.is_height || f.is_cover) {
                    cls += ' is-fill';
                }
                return cls;
            },

            // 数据魔方图片、视频容器上的样式
            layout_data_magic_media_style(item, config) {
                var media = this.layout_data_magic_media(item, config) || {};
                return media.media_container_style || '';
            },

            // 布局：手机模式不独行（勾选=保持多列比例；默认=独行）
            layout_is_mobile_no_stack(config) {
                config = config || {};
                if (config.is_mobile_no_stack !== undefined && config.is_mobile_no_stack !== null && config.is_mobile_no_stack !== '') {
                    return parseInt(config.is_mobile_no_stack, 10) === 1;
                }
                // 兼容旧字段：is_mobile_stack=0 表示不独行
                if (config.is_mobile_stack !== undefined && config.is_mobile_stack !== null && config.is_mobile_stack !== '') {
                    return parseInt(config.is_mobile_stack, 10) === 0;
                }
                return false;
            },

            // 多列列宽：不独行时按 value_arr 十二栅格比例并排
            // 独行/单列用 width:auto，让左右外边距正常内缩，不会 100%+margin 撑出屏幕
            layout_column_style(v, index) {
                if ((v || null) == null || (v.value_arr || null) == null || v.value_arr.length <= 1) {
                    return 'width:auto;max-width:100%;box-sizing:border-box;';
                }
                if (!this.layout_is_mobile_no_stack(v.config)) {
                    return 'width:auto;max-width:100%;box-sizing:border-box;';
                }
                var n = parseInt(v.value_arr[index] || 0, 10);
                if (n <= 0) {
                    n = 12;
                }
                return 'width:' + ((n / 12) * 100) + '%;float:left;box-sizing:border-box;max-width:100%;';
            },

            // 以下样式一律直出设计页已保存的 frontend_config，不做解析/重算
            // 已保存的前端配置
            layout_fc(config) {
                if ((config || null) == null || (config.frontend_config || null) == null) {
                    return {};
                }
                return config.frontend_config;
            },
            // 前端配置里的一个字符串字段
            layout_fc_str(config, key) {
                var v = this.layout_fc(config)[key];
                return (v === undefined || v === null) ? '' : String(v);
            },

            // 容器/模块完整 ent class
            layout_ent_class(config) {
                return this.layout_fc_str(config, 'ent').replace(/\s+/g, ' ').trim();
            },

            // 模块是否开启
            layout_module_is_on(item) {
                if (!item || item.status === undefined || item.status === null || item.status === '') {
                    return true;
                }
                return parseInt(item.status, 10) === 1;
            },

            // 布局外层 class（边距/边线/圆角）
            layout_outer_ent_class(config) {
                return this.layout_fc_str(config, 'outer_ent').replace(/\s+/g, ' ').trim();
            },

            // 布局内层 class（限宽居中）
            // WXSS 不支持 :not()（普通渲染引擎），用独立的 limit 类做正选，不靠反选
            layout_inner_ent_class(config) {
                var ent = this.layout_fc_str(config, 'ent').replace(/\s+/g, ' ').trim();
                // 系统标准限宽（am-container）走限宽样式，其余走 100% 铺满
                if (ent.indexOf('am-container') >= 0) {
                    ent += ' layout-content-children-limit';
                }
                return ent;
            },

            // 布局外层 style（圆角/边线色/边距变量）
            layout_outer_style(config) {
                var style = this.layout_fc_str(config, 'outer_style');
                if (style.indexOf('--l-') === -1) {
                    style += this.layout_screen_style_vars(config) + this.layout_screen_radius_style(config, style);
                }
                // 手机端 CSS 只读 --l-sm-*；未配小屏时把中屏变量补成小屏，避免嵌套 var 回退在 H5 里告警/失效
                return this.layout_fill_sm_vars_from_md(style);
            },

            // 布局内层 style
            layout_inner_style(config) {
                return this.layout_fc_str(config, 'style');
            },

            // 容积内容样式
            layout_content_style(config) {
                var style = this.layout_style_strip_incomplete_border(this.layout_fc_str(config, 'style'));
                if (style.indexOf('--l-') === -1) {
                    style += this.layout_screen_style_vars(config) + this.layout_screen_radius_style(config, style);
                }
                return this.layout_fill_sm_vars_from_md(style);
            },

            // 小屏缺变量时用中屏顶上
            layout_fill_sm_vars_from_md(style) {
                style = String(style || '');
                var keys = ['mt', 'mr', 'mb', 'ml', 'pt', 'pr', 'pb', 'pl', 'bt', 'br', 'bb', 'bl', 'st', 'sr', 'sb', 'sl'];
                for (var i = 0; i < keys.length; i++) {
                    var k = keys[i];
                    if (new RegExp('--l-sm-' + k + '\\s*:').test(style)) {
                        continue;
                    }
                    var m = style.match(new RegExp('--l-md-' + k + '\\s*:\\s*([^;]+);'));
                    if (m) {
                        style += '--l-sm-' + k + ':' + String(m[1]).trim() + ';';
                    }
                }
                return style;
            },

            // 边距、边线按配置数值拼成 CSS 变量，手机端样式只取小屏
            layout_screen_style_vars(config) {
                config = config || {};
                var sizes = ['sm', 'md', 'lg'];
                var sides = ['top', 'right', 'bottom', 'left'];
                var side_key = { top: 't', right: 'r', bottom: 'b', left: 'l' };
                var groups = [
                    { field: 'margin', name: 'm' },
                    { field: 'padding', name: 'p' },
                    { field: 'border_width', name: 'b' }
                ];
                var border_style = { solid: 1, dashed: 1, dotted: 1, double: 1 };
                var style = '';
                var i;
                var g;
                var s;
                for (i = 0; i < sizes.length; i++) {
                    for (g = 0; g < groups.length; g++) {
                        for (s = 0; s < sides.length; s++) {
                            var raw = config['style_' + sizes[i] + '_' + groups[g].field + '_' + sides[s]];
                            if (raw === undefined || raw === null || raw === '') {
                                continue;
                            }
                            var n = parseInt(raw, 10);
                            if (isNaN(n) || n <= 0) {
                                continue;
                            }
                            if (n > 100) {
                                n = 100;
                            }
                            style += '--l-' + sizes[i] + '-' + groups[g].name + side_key[sides[s]] + ':' + n + 'px;';
                        }
                    }
                    for (s = 0; s < sides.length; s++) {
                        var line = String(config['style_' + sizes[i] + '_border_style_' + sides[s]] || '');
                        if (!border_style[line]) {
                            continue;
                        }
                        style += '--l-' + sizes[i] + '-s' + side_key[sides[s]] + ':' + line + ';';
                    }
                }
                return style;
            },

            // 旧数据圆角 class 已去掉，这里按保存的数值补一行
            layout_screen_radius_style(config, saved) {
                config = config || {};
                if (String(saved || '').indexOf('border-radius') !== -1) {
                    return '';
                }
                var sizes = ['md', 'sm', 'lg'];
                var corners = ['top_left', 'top_right', 'bottom_right', 'bottom_left'];
                var i;
                var c;
                for (i = 0; i < sizes.length; i++) {
                    var prefix = 'style_' + sizes[i] + '_border_radius';
                    var vals = [];
                    var has = false;
                    for (c = 0; c < corners.length; c++) {
                        var raw = config[prefix + '_' + corners[c]];
                        if (raw !== undefined && raw !== null && raw !== '' && !isNaN(parseInt(raw, 10))) {
                            has = true;
                            var n = parseInt(raw, 10);
                            if (n < 0) {
                                n = 0;
                            }
                            if (n > 1000) {
                                n = 1000;
                            }
                            vals.push(n);
                        } else {
                            vals.push(0);
                        }
                    }
                    var piece = '';
                    if (has) {
                        if (vals[0] === vals[1] && vals[1] === vals[2] && vals[2] === vals[3]) {
                            if (vals[0] > 0) {
                                piece = vals[0] + 'px';
                            }
                        } else if (vals[0] > 0 || vals[1] > 0 || vals[2] > 0 || vals[3] > 0) {
                            piece = vals[0] + 'px ' + vals[1] + 'px ' + vals[2] + 'px ' + vals[3] + 'px';
                        }
                    } else if (config[prefix] !== undefined && config[prefix] !== '' && !isNaN(parseInt(config[prefix], 10))) {
                        var legacy = parseInt(config[prefix], 10);
                        if (legacy > 0) {
                            if (legacy > 1000) {
                                legacy = 1000;
                            }
                            piece = legacy + 'px';
                        }
                    }
                    if (piece) {
                        return 'border-radius:' + piece + ';';
                    }
                }
                return '';
            },

            // 背景色/渐变层
            layout_bg_color_style(config) {
                return this.layout_fc_str(config, 'bg_color_style');
            },

            // 背景图层
            layout_bg_image_style(config) {
                return this.layout_fc_str(config, 'bg_image_style');
            },

            // 模块外层：内容样式 + 色层
            layout_module_box_style(config) {
                var style = this.layout_style_strip_incomplete_border(this.layout_content_style(config) + this.layout_bg_color_style(config));
                var theme = parseInt((config || {}).coupon_theme, 10);
                if (!theme) {
                    return style;
                }
                var top_raw = (config || {}).style_padding_top;
                var bottom_raw = (config || {}).style_padding_bottom;
                var top_blank = top_raw === undefined || top_raw === null || String(top_raw) === '';
                var bottom_blank = bottom_raw === undefined || bottom_raw === null || String(bottom_raw) === '';
                if (theme === 4 && (top_blank || bottom_blank)) {
                    style = style.replace(/padding\s*:\s*(0|8)px\s+(10|12)px\s+(0|8)px\s+\2px\s*;?/i, function(_, top, side, bottom) {
                        return 'padding:' + (top_blank ? '8' : top) + 'px ' + side + 'px ' + (bottom_blank ? '8' : bottom) + 'px ' + side + 'px;';
                    });
                } else if (theme === 2) {
                    style = style.replace(/padding\s*:\s*8px\s+(10|12)px\s+8px\s+\1px\s*;?/i, 'padding:0px $1px 0px $1px;');
                } else if (theme !== 4) {
                    style = style.replace(/padding\s*:\s*8px\s+(?:0|10|12)px\s+8px\s+(?:0|10|12)px\s*;?/i, '');
                }
                if (!/padding(?:-top|-right|-bottom|-left)?\s*:/i.test(style) && (theme === 2 || theme === 4)) {
                    var pad = this.layout_coupon_padding_style(config, 'style_');
                    if (theme === 4 && pad && (top_blank || bottom_blank)) {
                        pad = pad.replace(/^padding\s*:\s*(\d+)px\s+(\d+)px\s+(\d+)px\s+(\d+)px;/i, function(_, top, right, bottom, left) {
                            if (top_blank && top === '0') {
                                top = '8';
                            }
                            if (bottom_blank && bottom === '0') {
                                bottom = '8';
                            }
                            return 'padding:' + top + 'px ' + right + 'px ' + bottom + 'px ' + left + 'px;';
                        });
                    }
                    style = (pad || (theme === 4 ? 'padding:8px 10px 8px 10px;' : 'padding:0px 10px 0px 10px;')) + style;
                }
                style = style.replace(/margin\s*:\s*0px\s+10px\s+0px\s+10px\s*;?/i, 'margin:8px 10px 8px 10px;');
                if (!/margin(?:-top|-right|-bottom|-left)?\s*:/i.test(style)) {
                    style = 'margin:8px 10px 8px 10px;' + style;
                }
                return style;
            },

            // 模块图层
            layout_module_bg_image_style(config) {
                return this.layout_bg_image_style(config);
            },

            // 文章标题行 class（开关开=与标题同行靠右，关=独立一行；info_top=数据在标题上方）
            article_meta_class(config) {
                config = config || {};
                var show_time = parseInt(config.article_is_show_time || 0, 10) === 1;
                var show_access = parseInt(config.article_is_show_access || 0, 10) === 1;
                if (!show_time && !show_access) {
                    return 'module-article-meta';
                }
                var show_info = parseInt(config.article_is_show_info || 0, 10) === 1;
                var info_top = parseInt(config.article_is_info_top || 0, 10) === 1;
                return 'module-article-meta ' + (show_info ? 'module-article-meta-with-info' : 'module-article-meta-info-alone') + (info_top ? ' module-article-meta-info-top' : '');
            },
            // 文章标题：默认 1 行，可选 2 行
            article_title_class(config) {
                var n = parseInt(this.layout_goods_cfg(config, 'article_title_line', 1), 10);
                var cls = 'module-article-title ' + ((n === 2) ? 'module-article-title-line-2' : 'single-text');
                var size = parseInt(this.layout_goods_cfg(config, 'article_title_font_size', 0), 10);
                if (!isNaN(size) && size > 0) {
                    cls += ' module-article-title-custom-size';
                }
                return cls;
            },
            // 文章标题的字号、颜色和对齐
            article_title_style(config, item) {
                var style = this.article_meta_style(config, 'article_title_font_size', 'article_title_color');
                var align = this.layout_goods_cfg(config, 'article_title_align', 'left');
                if (['left', 'center', 'right'].indexOf(align) < 0) {
                    align = 'left';
                }
                style += 'text-align:' + align + ';';
                if (this.layout_goods_flag(config, 'article_title_bold')) {
                    style += 'font-weight:700;';
                }
                if (style.indexOf('color:') < 0 && item && item.title_color) {
                    var color = String(item.title_color).replace(/^\s+|\s+$/g, '');
                    if (/^(#([0-9a-fA-F]{3,8})|(rgb|rgba|hsl|hsla)\([0-9.,%\s]+\))$/.test(color)) {
                        style += 'color:' + color + ';';
                    }
                }
                return style;
            },
            // 文章时间、浏览数的字号和颜色
            article_meta_style(config, size_key, color_key) {
                var style = this.layout_goods_text_style(config, size_key, color_key);
                if (style.indexOf('font-size:') >= 0 && style.indexOf('line-height:') < 0) {
                    style += 'line-height:1.4;';
                }
                return style;
            },
            // 文章浏览图标大小，跟着浏览数字号
            article_access_icon_size(config) {
                var size = parseInt(this.layout_goods_cfg(config, 'article_access_font_size', 0), 10);
                if (!isNaN(size) && size > 0) {
                    if (size > 100) {
                        size = 100;
                    }
                    return size + 'px';
                }
                return '24rpx';
            },
            // 文章浏览图标颜色
            article_access_icon_color(config) {
                var color = String(this.layout_goods_cfg(config, 'article_access_color', '') || '').replace(/^\s+|\s+$/g, '');
                if (/^(#([0-9a-fA-F]{3,8})|(rgb|rgba|hsl|hsla)\([0-9.,%\s]+\))$/.test(color)) {
                    return color;
                }
                return 'var(--text-weak-color, #999)';
            }
        }
    };
</script>