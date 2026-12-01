<template>
    <view :class="'module-list-rolling ' + (navDotEnt || '')" :style="roll_style">
        <scroll-view
            class="module-list-rolling-scroll"
            scroll-x
            :scroll-left="scroll_left"
            scroll-with-animation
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
        <view v-if="showDots && page_count > 1" class="module-list-rolling-dots">
            <view
                v-for="(d, i) in page_count"
                :key="i"
                :class="'module-list-rolling-dot ' + (current === i ? 'active' : '')"
                :style="current === i ? ('background:' + theme_color) : ''">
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
                var avail = this.box_height - this.dots_height - this.item_extra - text;
                if (avail < 0) {
                    avail = 0;
                }
                if (avail < cfg) {
                    return Math.floor(avail);
                }
                return cfg;
            },
            roll_style() {
                if (!this.fitView) {
                    return '';
                }
                return '--dmc-roll-w:' + this.used_item_width + 'px;--dmc-roll-img-h:' + this.used_image_height + 'px';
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
            clear_timer() {
                if (this.timer) {
                    clearInterval(this.timer);
                    this.timer = null;
                }
            },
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
                    if (next >= self.page_count) {
                        next = 0;
                    }
                    self.go_index(next);
                }, parseInt(this.interval, 10) || 3000);
            },
            go_index(idx) {
                this.current = idx;
                var left = idx * this.step;
                // 同值不触发滚动时先微调再设回
                if (Math.abs((this.scroll_left || 0) - left) < 0.5) {
                    this.scroll_left = left + 1;
                    var self = this;
                    this.$nextTick(function () {
                        self.scroll_left = left;
                    });
                } else {
                    this.scroll_left = left;
                }
            },
            scroll_event(e) {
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
                }
            },
            touch_start() {
                this.pause = true;
            },
            touch_end() {
                var self = this;
                setTimeout(function () {
                    self.pause = false;
                }, 800);
            },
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
            read_text() {
                var el = this.$el;
                if (!el || !el.querySelectorAll || typeof window === 'undefined' || !window.getComputedStyle) {
                    return;
                }
                var nodes = el.querySelectorAll('.item-bottom');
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
    .module-list-rolling-dots {
        display: flex;
        flex-direction: row;
        justify-content: center;
        align-items: center;
        padding: 12rpx 0 4rpx;
    }
    .module-list-rolling-dot {
        width: 12rpx;
        height: 12rpx;
        border-radius: 50%;
        background: rgba(0, 0, 0, 0.2);
        margin: 0 6rpx;
    }
</style>
<!-- H5：scroll-view 内层才是真正滚动层，必须穿透隐藏，否则滚动条显隐会撑高导致抖动 -->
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
</style>
