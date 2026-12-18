<template>
    <view :class="'module-list-rolling ' + (navDotEnt || '') + ' is-pos-' + nav_pos" :style="roll_style">
        <scroll-view
            class="module-list-rolling-scroll"
            scroll-x
            :scroll-left="scroll_left"
            :scroll-with-animation="animate_scroll"
            :show-scrollbar="false"
            :enhanced="rolling_enhanced"
            enable-flex
            @scroll="scroll_event"
            @touchstart="touch_start"
            @touchend="touch_end">
            <view class="module-list-rolling-track">
                <slot></slot>
            </view>
        </scroll-view>
        <view v-if="nav_on && page_count > 1 && nav_kind === 'number'" class="module-list-rolling-fraction" :style="nav_fraction_style" @tap.stop="go_index((current + 1) % page_count)">
            <text class="cur" :style="nav_fraction_cur_style">{{ current + 1 }}</text>
            <text>/{{ page_count }}</text>
        </view>
        <view v-else-if="nav_on && page_count > 1 && nav_kind === 'progress'" class="module-list-rolling-progress" :class="nav_side ? 'is-vertical' : ''" :style="nav_progress_track_style">
            <view v-for="(d, i) in page_count" :key="i" class="module-list-rolling-progress-seg" :class="i < current ? 'is-done' : (i === current ? 'is-on' : '')" @tap.stop="go_index(i)">
                <view class="module-list-rolling-progress-fill" :class="(i === current && autoplay ? 'is-run' : '') + (i === current && pause ? ' is-hold' : '')"></view>
            </view>
        </view>
        <view v-else-if="nav_on && page_count > 1" class="module-list-rolling-dots" :class="'is-' + nav_kind + (nav_side && nav_kind === 'line' ? ' is-vertical' : '')" :style="nav_box_style">
            <view
                v-for="(d, i) in page_count"
                :key="i"
                :class="'module-list-rolling-dot ' + (current === i ? 'active' : '')"
                :style="nav_item_style(i)"
                @tap.stop="go_index(i)">
            </view>
        </view>
    </view>
</template>
<script>
    export default {
        props: {
            // 与 PC flexslider itemWidth / itemMargin 一致，单位 CSS px
            itemWidth: { type: [Number, String], default: 200 },
            itemMargin: { type: [Number, String], default: 20 },
            autoplay: { type: Boolean, default: false },
            showDots: { type: Boolean, default: false },
            navDotEnt: { type: String, default: '' },
            roll: { type: Object, default: function () { return {}; } },
            count: { type: [Number, String], default: 0 },
            interval: { type: [Number, String], default: 3000 },
            // 数据魔方：卡片宽不超过格子，图片高默认用配置宽度，格子不够时先扣掉标题价格
            fitView: { type: Boolean, default: false }
        },
        data() {
            const app = getApp();
            // enhanced 仅微信小程序对 show-scrollbar 生效；H5 开了反而易异常，用 CSS 隐藏滚动条
            var rolling_enhanced = false;
            // #ifdef MP-WEIXIN
            rolling_enhanced = true;
            // #endif
            return {
                scroll_left: 0,
                current: 0,
                timer: null,
                pause: false,
                animate_scroll: true,
                ignore_scroll: false,
                rolling_enhanced: rolling_enhanced,
                theme_color: (app && app.globalData && app.globalData.get_theme_color)
                    ? (app.globalData.get_theme_color() || '#1677ff')
                    : '#1677ff',
                box_width: 0,
                box_height: 0,
                text_height: 0,
                dots_height: 0,
                item_extra: 0,
                measure_timer: null
            };
        },
        computed: {
            item_width_px() {
                return parseInt(this.itemWidth, 10) || 200;
            },
            used_item_width() {
                var w = this.item_width_px;
                if (this.fitView && this.box_width > 0 && w > this.box_width) {
                    var fit = this.box_width - this.item_margin_px;
                    if (fit < 48) {
                        fit = this.box_width;
                    }
                    return Math.floor(fit);
                }
                return w;
            },
            // 图片高跟卡片宽走，不跟格子高走。格子扣掉标题后更矮，才把图片压矮
            used_image_height() {
                var cfg = this.used_item_width;
                if (!this.fitView || !(this.box_height > 0)) {
                    return cfg;
                }
                var text = this.text_height > 0 ? this.text_height : 64;
                var avail = this.box_height - this.dots_height - this.item_extra - text - 8;
                var room = Math.floor(avail);
                if (room > 48 && room < cfg) {
                    return room;
                }
                return cfg;
            },
            roll_style() {
                var n = parseInt(this.roll && this.roll.nav_inset, 10);
                if (isNaN(n)) {
                    n = 10;
                }
                n = Math.max(0, Math.min(80, n));
                var style = '--roll-nav-inset:' + n + 'px;';
                if (!this.fitView) {
                    return style;
                }
                return style + '--dmc-roll-w:' + this.used_item_width + 'px;--dmc-roll-img-h:' + this.used_image_height + 'px';
            },
            item_margin_px() {
                var n = parseInt(this.itemMargin, 10);
                return isNaN(n) ? 20 : n;
            },
            step() {
                return this.used_item_width + this.item_margin_px;
            },
            page_count() {
                return parseInt(this.count, 10) || 0;
            },
            nav_kind() {
                var raw = (this.roll && this.roll.nav_style) || '';
                if (['dot', 'number', 'line', 'progress'].indexOf(raw) >= 0) {
                    return raw;
                }
                return 'dot';
            },
            nav_on() {
                if (!this.showDots) {
                    return false;
                }
                return this.nav_kind !== 'none';
            },
            motion_center() {
                return this.roll && this.roll.motion === 'center';
            },
            nav_box_style() {
                var gap = this.nav_px('nav_gap');
                return gap ? ('gap:' + gap) : '';
            },
            nav_pos() {
                var pos = this.roll && this.roll.nav_position;
                if (['tl', 'tc', 'tr', 'ml', 'mr', 'bl', 'bc', 'br'].indexOf(pos) === -1) {
                    return this.nav_kind === 'number' ? 'br' : 'bc';
                }
                return pos;
            },
            nav_side() {
                return ['tl', 'ml', 'bl', 'tr', 'mr', 'br'].indexOf(this.nav_pos) >= 0;
            },
            nav_fraction_style() {
                var size = this.nav_px('nav_font_size', 10) || '12px';
                var pad = this.nav_px('nav_pad', 0) || '6px';
                var radius = this.nav_px('nav_radius', 0) || '20px';
                var bg = this.nav_field_color('nav_color', 'rgba(0,0,0,.45)');
                var color = this.nav_field_color('nav_text_color', 'rgba(255,255,255,.75)');
                var border = parseInt(this.roll && this.roll.nav_border_width, 10);
                if (isNaN(border) || border < 0) {
                    border = 1;
                }
                if (border > 10) {
                    border = 10;
                }
                var border_color = this.nav_field_color('nav_border_color', 'rgba(255,255,255,.65)');
                return 'font-size:' + size + ';padding:' + pad + ' ' + pad + ';border-radius:' + radius + ';background:' + bg + ';color:' + color + ';border:' + border + 'px solid ' + border_color + ';box-sizing:border-box;';
            },
            nav_fraction_cur_style() {
                var size = this.nav_px('nav_font_active_size', 10) || '14px';
                return 'color:' + this.nav_field_color('nav_text_active_color', '#fff') + ';font-size:' + size + ';';
            },
            nav_progress_track_style() {
                var radius = this.nav_px('nav_radius', 0) || '2px';
                var width = parseInt(this.roll && this.roll.nav_width, 10);
                var height = parseInt(this.roll && this.roll.nav_height, 10);
                var size = parseInt(this.roll && this.roll.nav_size, 10);
                var dur = parseInt(this.interval, 10) || 3000;
                var css = '--roll-wait:' + dur + 'ms;--roll-nav-color:' + this.nav_field_color('nav_color', 'rgba(255,255,255,.35)') + ';--roll-nav-active:' + this.nav_field_color('nav_active_color', '#fff') + ';--roll-nav-radius:' + radius + ';';
                if (!isNaN(width) && width > 0) {
                    css += '--roll-nav-w:' + width + 'px;';
                }
                if (!isNaN(height) && height > 0) {
                    css += '--roll-nav-h:' + height + 'px;';
                } else if (!isNaN(size) && size > 0) {
                    css += '--roll-nav-h:' + size + 'px;';
                }
                return css;
            }
        },
        watch: {
            autoplay: {
                immediate: true,
                handler() {
                    this.rebind_timer();
                }
            },
            interval() {
                this.rebind_timer();
            },
            count() {
                this.rebind_timer();
                this.measure_box();
            }
        },
        mounted() {
            this.measure_box();
            var self = this;
            this._on_resize = function () {
                self.measure_box();
            };
            if (typeof uni !== 'undefined' && uni.onWindowResize) {
                uni.onWindowResize(this._on_resize);
            }
        },
        beforeDestroy() {
            this.clear_timer();
            this.clear_measure();
        },
        // #ifdef VUE3
        beforeUnmount() {
            this.clear_timer();
            this.clear_measure();
        },
        // #endif
        methods: {
            // 清除定时器
            clear_timer() {
                if (this.timer) {
                    clearInterval(this.timer);
                    this.timer = null;
                }
            },
            // 重新绑定定时器
            rebind_timer() {
                this.clear_timer();
                if (!this.autoplay || this.page_count <= 1 || this.step <= 0) {
                    return;
                }
                var self = this;
                this.timer = setInterval(function () {
                    if (self.pause) {
                        return;
                    }
                    var next = self.current + 1;
                    var restart = false;
                    if (next >= self.page_count) {
                        next = 0;
                        restart = true;
                    }
                    self.go_index(next, restart);
                }, parseInt(this.interval, 10) || 3000);
            },
            // 指示器字段颜色
            nav_field_color(key, fallback) {
                var raw = String((this.roll && this.roll[key]) || '').trim();
                if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(raw) || /^(rgb|rgba|hsl|hsla)\([0-9a-zA-Z\s.,%/]+\)$/.test(raw)) {
                    return raw;
                }
                return fallback;
            },
            // 指示器尺寸像素
            nav_px(key, min) {
                var n = parseInt(this.roll && this.roll[key], 10);
                if (isNaN(n) || n <= 0) {
                    return '';
                }
                if (min && n < min) {
                    n = min;
                }
                return n + 'px';
            },
            // 指示器颜色
            nav_color(active) {
                var raw = this.roll ? (active ? this.roll.nav_active_color : this.roll.nav_color) : '';
                raw = String(raw || '').trim();
                if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$/.test(raw) || /^(rgb|rgba|hsl|hsla)\([0-9a-zA-Z\s.,%/]+\)$/.test(raw)) {
                    return raw;
                }
                return active ? this.theme_color : '';
            },
            // 指示器项样式
            nav_item_style(i) {
                var on = this.current === i;
                var size = this.nav_px('nav_size', 4);
                var radius = this.nav_px('nav_radius');
                var color = this.nav_color(false);
                var active = this.nav_color(true);
                var css = '';
                if (this.nav_kind === 'dot') {
                    if (size) {
                        css += 'width:' + size + ';height:' + size + ';';
                    }
                    if (radius) {
                        css += 'border-radius:' + radius + ';';
                    }
                    css += 'background:' + (on ? active : (color || 'rgba(0,0,0,.2)')) + ';';
                } else if (this.nav_kind === 'line') {
                    var bar_w = parseInt(this.roll && this.roll.nav_width, 10);
                    var bar_h = parseInt(this.roll && this.roll.nav_height, 10);
                    var len = (!isNaN(bar_w) && bar_w > 0) ? (bar_w + 'px') : (size || '14px');
                    var thick = (!isNaN(bar_h) && bar_h > 0) ? (bar_h + 'px') : '3px';
                    if (this.nav_side) {
                        css += 'width:' + thick + ';height:' + len + ';';
                    } else {
                        css += 'width:' + len + ';height:' + thick + ';';
                    }
                    css += 'border-radius:' + (radius || '6rpx') + ';';
                    css += 'background:' + (on ? active : (color || 'rgba(0,0,0,.2)')) + ';';
                } else if (this.nav_kind === 'progress') {
                    css += 'height:' + (size || '6rpx') + ';border-radius:' + (radius || '6rpx') + ';';
                    css += 'background:' + (on ? active : (color || 'rgba(0,0,0,.15)')) + ';';
                }
                return css;
            },
            // 居中标记当前项
            mark_center() {
                if (!this.motion_center || !this.$el || !this.$el.querySelectorAll) {
                    return;
                }
                var nodes = this.$el.querySelectorAll('.layout-rolling-item');
                var i;
                for (i = 0; i < nodes.length; i++) {
                    if (nodes[i].classList) {
                        nodes[i].classList.toggle('is-roll-on', i === this.current);
                    }
                }
            },
            // 进度条推进
            progress_go(e) {
                var pages = this.page_count;
                if (pages < 2) {
                    return;
                }
                var point = (e && e.detail) || {};
                var x = point.x;
                var y = point.y;
                if (e && e.changedTouches && e.changedTouches[0]) {
                    x = e.changedTouches[0].clientX;
                    y = e.changedTouches[0].clientY;
                }
                var self = this;
                uni.createSelectorQuery().in(this).select('.module-list-rolling-progress').boundingClientRect(function (rect) {
                    if (!rect) {
                        return;
                    }
                    var ratio = self.nav_side ? ((rect.bottom - y) / (rect.height || 1)) : ((x - rect.left) / (rect.width || 1));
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
                    self.go_index(idx);
                }).exec();
            },
            // 推进索引
            go_index(idx, instant) {
                this.current = idx;
                this.$nextTick(this.mark_center);
                var left = idx * this.step;
                var self = this;
                this.ignore_scroll = true;
                var release = function () {
                    setTimeout(function () {
                        self.ignore_scroll = false;
                    }, instant ? 80 : 450);
                };
                // 回到第一页时直接跳回，避免倒着滑回去后停住
                if (instant) {
                    this.animate_scroll = false;
                    this.scroll_left = left + 1;
                    this.$nextTick(function () {
                        self.scroll_left = left;
                        self.$nextTick(function () {
                            self.animate_scroll = true;
                            release();
                        });
                    });
                    return;
                }
                if (Math.abs((this.scroll_left || 0) - left) < 0.5) {
                    this.scroll_left = left + 1;
                    this.$nextTick(function () {
                        self.scroll_left = left;
                        release();
                    });
                } else {
                    this.scroll_left = left;
                    release();
                }
            },
            // 滚动事件
            scroll_event(e) {
                if (this.ignore_scroll) {
                    return;
                }
                var left = (e.detail && e.detail.scrollLeft) || 0;
                var idx = Math.round(left / this.step);
                if (idx < 0) {
                    idx = 0;
                }
                if (idx >= this.page_count) {
                    idx = this.page_count - 1;
                }
                if (idx !== this.current) {
                    this.current = idx;
                    this.$nextTick(this.mark_center);
                }
            },
            // 触摸开始（暂停自动播）
            touch_start() {
                this.pause = true;
            },
            // 触摸结束（恢复自动播）
            touch_end() {
                var self = this;
                // setTimeout
                setTimeout(function () {
                    self.pause = false;
                }, 800);
            },
            // 清除测量定时器
            clear_measure() {
                if (this.measure_timer) {
                    clearTimeout(this.measure_timer);
                    this.measure_timer = null;
                }
                if (this._on_resize && typeof uni !== 'undefined' && uni.offWindowResize) {
                    uni.offWindowResize(this._on_resize);
                    this._on_resize = null;
                }
            },
            // 向上查找祖先节点
            find_up(el, className) {
                var node = el;
                while (node) {
                    if (node.classList && node.classList.contains(className)) {
                        return node;
                    }
                    node = node.parentNode;
                }
                return null;
            },
            // 量格子本身。滚动条节点会被内容撑开，不能拿它的宽高当容器
            read_cell() {
                var el = this.$el;
                if (!el) {
                    return;
                }
                var cell = this.find_up(el, 'item-data-magic');
                if (!cell || !(cell.clientHeight > 0)) {
                    return;
                }
                var width = cell.clientWidth;
                var height = cell.clientHeight;
                var mod = this.find_up(el, 'data-magic-module');
                if (mod && typeof window !== 'undefined' && window.getComputedStyle) {
                    var cs = window.getComputedStyle(mod);
                    width -= (parseFloat(cs.paddingLeft) || 0) + (parseFloat(cs.paddingRight) || 0);
                    height -= (parseFloat(cs.paddingTop) || 0) + (parseFloat(cs.paddingBottom) || 0);
                }
                if (width > 0) {
                    this.box_width = width;
                }
                if (height > 0) {
                    this.box_height = height;
                }
            },
            // 读取展示文案
            read_text() {
                var el = this.$el;
                if (!el || !el.querySelectorAll || typeof window === 'undefined' || !window.getComputedStyle) {
                    return;
                }
                var nodes = el.querySelectorAll('.item-info');
                var max = 0;
                var i;
                for (i = 0; i < nodes.length; i++) {
                    var cs = window.getComputedStyle(nodes[i]);
                    var h = nodes[i].offsetHeight + (parseFloat(cs.marginTop) || 0) + (parseFloat(cs.marginBottom) || 0);
                    if (h > max) {
                        max = h;
                    }
                }
                if (max > 0) {
                    this.text_height = Math.ceil(max);
                }
                var dots = el.querySelector('.module-list-rolling-dots');
                this.dots_height = dots && dots.offsetHeight ? dots.offsetHeight : 0;
                var item = el.querySelector('.layout-rolling-item');
                var extra = 0;
                if (item) {
                    var ics = window.getComputedStyle(item);
                    extra = (parseFloat(ics.paddingTop) || 0) + (parseFloat(ics.paddingBottom) || 0) + (parseFloat(ics.borderTopWidth) || 0) + (parseFloat(ics.borderBottomWidth) || 0);
                }
                this.item_extra = extra;
            },
            // 测量容器尺寸
            measure_box() {
                if (!this.fitView) {
                    return;
                }
                var self = this;
                var run = function () {
                    self.read_cell();
                    self.$nextTick(function () {
                        self.read_text();
                    });
                };
                this.$nextTick(run);
                if (this.measure_timer) {
                    clearTimeout(this.measure_timer);
                }
                this.measure_timer = setTimeout(run, 200);
            }
        }
    };
</script>
<style scoped>
    .module-list-rolling {
        position: relative;
        width: 100%;
        box-sizing: border-box;
        overflow: hidden;
    }
    .module-list-rolling-scroll {
        width: 100%;
        overflow: hidden;
    }
    .module-list-rolling-track {
        display: flex;
        flex-direction: row;
        flex-wrap: nowrap;
        width: max-content;
    }
    .module-list-rolling-dots,
    .module-list-rolling-fraction,
    .module-list-rolling-progress {
        position: absolute;
        z-index: 5;
    }
    .is-pos-tl .module-list-rolling-dots,
    .is-pos-tl .module-list-rolling-fraction,
    .is-pos-tl .module-list-rolling-progress { top: var(--roll-nav-inset, 10px); left: var(--roll-nav-inset, 10px); }
    .is-pos-tc .module-list-rolling-dots,
    .is-pos-tc .module-list-rolling-fraction,
    .is-pos-tc .module-list-rolling-progress { top: var(--roll-nav-inset, 10px); left: 50%; transform: translateX(-50%); }
    .is-pos-tr .module-list-rolling-dots,
    .is-pos-tr .module-list-rolling-fraction,
    .is-pos-tr .module-list-rolling-progress { top: var(--roll-nav-inset, 10px); right: var(--roll-nav-inset, 10px); }
    .is-pos-ml .module-list-rolling-dots,
    .is-pos-ml .module-list-rolling-fraction,
    .is-pos-ml .module-list-rolling-progress { top: 50%; left: var(--roll-nav-inset, 10px); transform: translateY(-50%); }
    .is-pos-mr .module-list-rolling-dots,
    .is-pos-mr .module-list-rolling-fraction,
    .is-pos-mr .module-list-rolling-progress { top: 50%; right: var(--roll-nav-inset, 10px); transform: translateY(-50%); }
    .is-pos-bl .module-list-rolling-dots,
    .is-pos-bl .module-list-rolling-fraction,
    .is-pos-bl .module-list-rolling-progress { bottom: var(--roll-nav-inset, 10px); left: var(--roll-nav-inset, 10px); }
    .is-pos-bc .module-list-rolling-dots,
    .is-pos-bc .module-list-rolling-fraction,
    .is-pos-bc .module-list-rolling-progress { bottom: var(--roll-nav-inset, 10px); left: 50%; transform: translateX(-50%); }
    .is-pos-br .module-list-rolling-dots,
    .is-pos-br .module-list-rolling-fraction,
    .is-pos-br .module-list-rolling-progress { bottom: var(--roll-nav-inset, 10px); right: var(--roll-nav-inset, 10px); }
    .module-list-rolling-dots {
        display: flex;
        flex-direction: row;
        justify-content: center;
        align-items: center;
    }
    .module-list-rolling-dots.is-vertical {
        flex-direction: column;
    }
    .module-list-rolling-dots.is-vertical .module-list-rolling-dot {
        margin: 6rpx 0;
    }
    .module-list-rolling-progress {
        width: var(--roll-nav-w, 120px);
        max-width: calc(100% - var(--roll-nav-inset, 10px) * 2);
        height: var(--roll-nav-h, 3px);
        min-width: 0;
        overflow: hidden;
        box-sizing: border-box;
    }
    .module-list-rolling-progress.is-vertical {
        width: var(--roll-nav-h, 3px);
        max-width: none;
        height: var(--roll-nav-w, 120px);
        max-height: calc(100% - var(--roll-nav-inset, 10px) * 2);
        min-width: 0;
        min-height: 0;
    }
    .module-list-rolling-dots.is-progress {
        padding-left: 24rpx;
        padding-right: 24rpx;
    }
    .module-list-rolling-dots.is-progress .module-list-rolling-dot {
        flex: 1;
        width: auto;
        margin: 0 4rpx;
        height: 6rpx;
        border-radius: 6rpx;
    }
    .module-list-rolling-dot {
        width: 12rpx;
        height: 12rpx;
        border-radius: 50%;
        background: rgba(0, 0, 0, 0.2);
        margin: 0 6rpx;
        text-align: center;
        font-size: 22rpx;
        line-height: 28rpx;
    }
    .module-list-rolling-fraction {
        font-size: 24rpx;
        line-height: 1.2;
        color: rgba(255, 255, 255, 0.75);
        background: rgba(0, 0, 0, 0.45);
        border-radius: 20px;
        padding: 6px 10px;
    }
</style>
<style lang="scss">
/* #ifdef H5 */
.module-list-rolling,
.module-list-rolling uni-scroll-view,
.module-list-rolling .uni-scroll-view,
.module-list-rolling .uni-scroll-view-content {
    scrollbar-width: none !important;
    -ms-overflow-style: none !important;
}
.module-list-rolling ::-webkit-scrollbar,
.module-list-rolling uni-scroll-view::-webkit-scrollbar,
.module-list-rolling .uni-scroll-view::-webkit-scrollbar,
.module-list-rolling .uni-scroll-view-content::-webkit-scrollbar {
    display: none !important;
    width: 0 !important;
    height: 0 !important;
    background: transparent !important;
}
.module-list-rolling .uni-scroll-view {
    overflow-x: auto !important;
    overflow-y: hidden !important;
}
/* #endif */
.module-list-rolling-progress{display:flex;flex-direction:row;align-items:stretch;background:var(--roll-nav-color, rgba(255,255,255,.35));border-radius:var(--roll-nav-radius, 2px)}
.module-list-rolling-progress.is-vertical{flex-direction:column}
.module-list-rolling-progress-seg{position:relative;flex:1 1 0;min-width:0;height:100%;margin:0;background:transparent;overflow:hidden}
.module-list-rolling-progress.is-vertical .module-list-rolling-progress-seg{width:100%;height:auto;min-height:0;margin:0}
.module-list-rolling-progress-fill{position:absolute;left:0;top:0;right:0;bottom:0;background:var(--roll-nav-active, #fff);transform:scaleX(0);transform-origin:left center}
.module-list-rolling-progress.is-vertical .module-list-rolling-progress-fill{transform:scaleY(0);transform-origin:center top}
.module-list-rolling-progress-seg.is-done .module-list-rolling-progress-fill{transform:scaleX(1)}
.module-list-rolling-progress.is-vertical .module-list-rolling-progress-seg.is-done .module-list-rolling-progress-fill{transform:scaleY(1)}
.module-list-rolling-progress-seg.is-on .module-list-rolling-progress-fill.is-run{animation:layout-progress-x var(--roll-wait, 3000ms) linear forwards}
.module-list-rolling-progress.is-vertical .module-list-rolling-progress-seg.is-on .module-list-rolling-progress-fill.is-run{animation-name:layout-progress-y}
.module-list-rolling-progress-fill.is-hold{animation-play-state:paused}
@keyframes layout-progress-x{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes layout-progress-y{from{transform:scaleY(0)}to{transform:scaleY(1)}}
</style>
