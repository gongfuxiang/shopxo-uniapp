<template>
    <block v-if="rows.length > 0">
                                                        <block v-if="config.view_list_show_style == 'rolling'">
                                                            <view class="module-goods-content">
                                                                <layout-rolling
                                                                    :item-width="$parent.layout_rolling_item_width(config)"
                                                                    :item-margin="$parent.layout_rolling_item_margin(config)"
                                                                    :autoplay="$parent.layout_rolling_is_auto_play(config)"
                                                                    :interval="$parent.layout_rolling_interval(config)"
                                                                    :show-dots="$parent.layout_rolling_is_nav_dot(config)"
                                                                    :nav-dot-ent="$parent.layout_frontend_cfg(config, 'nav_dot_ent', '')"
                                                                    :count="rows.length">
                                                                    <view
                                                                        v-for="(item, index2spg) in rows"
                                                                        :key="index2spg"
                                                                        class="module-item layout-rolling-item"
                                                                        :style="$parent.layout_rolling_item_style(config)"
                                                                        @tap="$parent.layout_url_event"
                                                                        :data-value="item.goods_url || ''">
                                                                        <view
                                                                        :class="frontend.media_fixed.media_container_ent"
                                                                        :style="frontend.media_fixed.media_container_style">
                                                                            <image :src="item.images" :mode="$parent.layout_media_image_mode(frontend.media_fixed)" :class="$parent.layout_media_image_class(frontend.media_fixed, 'image')" :style="$parent.layout_media_image_style(frontend.media_fixed)" class="image"></image>
                                                                        </view>
                                                                        <view class="item-bottom">
                                                                            <block v-if="$parent.layout_goods_is_price_top(config)">
                                                                                <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                    <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                    <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </layout-rolling>
                                                            </view>
                                                        </block>
                                                        <block v-else-if="config.view_list_show_style == 'leftright'">
                                                            <!-- 左图右文 -->
                                                            <view :class="'module-goods-content module-list-content ' + frontend.list_ent">
                                                                <view v-for="(item, index2stwzy) in rows" :key="index2stwzy" class="item">
                                                                    <view class="module-item" :style="frontend.item_style" @tap="$parent.layout_url_event" :data-value="item.goods_url || ''">
                                                                        <view class="fl">
                                                                            <view
                                                                            :class="frontend.media_fixed.media_container_ent"
                                                                            :style="frontend.media_fixed.media_container_style">
                                                                                <image :src="item.images" :mode="$parent.layout_media_image_mode(frontend.media_fixed)" :class="$parent.layout_media_image_class(frontend.media_fixed, 'image')" :style="$parent.layout_media_image_style(frontend.media_fixed)" class="image"></image>
                                                                            </view>
                                                                        </view>
                                                                        <view class="fl" :style="frontend.item_right_style">
                                                                            <block v-if="$parent.layout_goods_is_price_top(config)">
                                                                                <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                    <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                    <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                    <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-else>
                                                            <!-- 默认列表 -->
                                                            <view :class="'module-goods-content module-list-content ' + frontend.list_ent">
                                                                <view v-for="(item, index2spm) in rows" :key="index2spm" class="item">
                                                                    <view class="module-item" :style="frontend.item_style">
                                                                        <view
                                                                        :class="frontend.media_fixed.media_container_ent"
                                                                        :style="frontend.media_fixed.media_container_style" @tap="$parent.layout_url_event"
                                                                        :data-value="item.goods_url || ''">
                                                                            <image :src="item.images" :mode="$parent.layout_media_image_mode(frontend.media_fixed)" :class="$parent.layout_media_image_class(frontend.media_fixed, 'image')" :style="$parent.layout_media_image_style(frontend.media_fixed)" class="image"></image>
                                                                        </view>
                                                                        <view class="item-bottom">
                                                                                <block v-if="$parent.layout_goods_is_price_top(config)">
                                                                                    <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                        <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                    <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                                </block>
                                                                                <block v-else>
                                                                                    <view :class="'module-title ' + $parent.layout_goods_title_line_class(config)" :style="$parent.layout_goods_title_style(config)">{{item.title}}</view>
                                                                                    <view class="module-price-box" :style="$parent.layout_goods_price_align_style(config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_price_font_size', 'goods_price_color')">{{item.price}}</text></text>
                                                                                        <text v-if="$parent.layout_goods_show_original(config, item)" class="module-price-original"><text class="module-price-symbol" :style="$parent.layout_goods_text_style(config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currencySymbol}}</text><text class="module-price-num" :style="$parent.layout_goods_text_style(config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                </block>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
    </block>
</template>
<script>
    import layoutRolling from '@/pages/design/components/layout/layout-rolling.vue';
    export default {
        components: {
            'layout-rolling': layoutRolling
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
                }
                return {
                    list_ent: fc.list_ent || '',
                    item_style: fc.item_style || '',
                    item_right_style: fc.item_right_style || '',
                    nav_dot_ent: fc.nav_dot_ent || '',
                    media_fixed: media
                };
            }
        }
    };
</script>
