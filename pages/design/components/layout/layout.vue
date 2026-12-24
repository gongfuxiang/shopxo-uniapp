<template>
    <view :class="theme_view + ' layout-list'">
        <block v-if="(propData || null) != null && propData.length > 0">
            <block v-for="(v, index) in propData" :key="index">
                <view v-if="(v.value || null) != null && (v.children || null) != null && v.children.length > 0 && (v.value_arr || null) != null && v.value_arr.length > 0 && v.children.length == v.value_arr.length && (v.status || 0) == 1"
                :class="'layout-view ' + layout_outer_ent_class(v.config) + layout_nav_host_class(v) + layout_nav_row_popup_class(index)"
                :style="layout_bg_color_style(v.config) + layout_outer_style(v.config)">
                    <view class="layout-bg-image-layer" :style="layout_bg_image_style(v.config)"></view>
                    <view
                    :class="'layout-content-children ' + layout_inner_ent_class(v.config) + layout_nav_host_class(v) + layout_nav_row_popup_class(index)"
                    :style="layout_inner_style(v.config)">
                        <block v-for="(vs, indexchn) in v.children" :key="indexchn">
                            <view :class="'layout-content-container ' + layout_ent_class(vs.config) + layout_nav_host_class(vs) + layout_nav_col_popup_class(index, indexchn)"
                            :style="layout_column_style(v, indexchn) + layout_content_style(vs.config) + layout_bg_color_style(vs.config)">
                                <view class="layout-bg-image-layer" :style="layout_bg_image_style(vs.config)"></view>
                                <block v-if="(vs.children || null) != null && vs.children.length > 0">
                                    <view v-for="(vss, indexlay) in vs.children" :key="indexlay" :class="'layout-content' + (vss.value == 'nav' ? ' layout-nav-host' : '') + layout_nav_popup_class(vss, index, indexchn, indexlay)">
                                        <view v-if="layout_module_is_on(vss) && (vss.config || null) != null && vss.config.length !== 0" :class="'module-content' + (vss.value == 'nav' ? ' layout-nav-host' : '') + layout_nav_popup_class(vss, index, indexchn, indexlay)">
                                            <view :class="'module-box module-' + vss.value + '-container'" :style="layout_module_box_style(vss.config)">
                                                <view class="layout-bg-image-layer" :style="layout_module_bg_image_style(vss.config)"></view>
                                                <!-- 单图 -->
                                                <block v-if="vss.value == 'images'">
                                                    <view
                                                    :class="'module-images-content module-images-overlay-host ' + vss.config.frontend_config.media_fixed.media_container_ent"
                                                    :style="vss.config.frontend_config.media_fixed.media_container_style">
                                                        <image @tap="layout_url_event" :data-value="vss.config.url || ''" :src="vss.config.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                        <view v-if="layout_images_overlay_has(vss.config)" :class="'module-images-overlay layout-overlay-pos-' + layout_images_overlay_pos(vss.config)" :style="layout_frontend_cfg(vss.config, 'overlay_style', '')">
                                                            <view v-if="(vss.config.content_title || '') !== ''" class="images-overlay-title" :style="layout_frontend_cfg(vss.config, 'title_style', '')">{{ vss.config.content_title }}</view>
                                                            <view v-if="(vss.config.content_desc || '') !== ''" class="images-overlay-desc" :style="layout_frontend_cfg(vss.config, 'desc_style', '')">{{ vss.config.content_desc }}</view>
                                                            <view v-if="(vss.config.content_button || '') !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')" @tap.stop="layout_url_event" :data-value="vss.config.url || ''">
                                                                    <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                    <text>{{ vss.config.content_button }}</text>
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 多图 -->
                                                <block v-else-if="vss.value == 'many-images'">
                                                    <block v-if="vss.config.view_list_show_style == 'rolling'">
                                                        <!-- 滚动：scroll-view 固定 item 宽（对齐 PC），自动播放/导航点由 layout-rolling 处理 -->
                                                        <layout-rolling
                                                            :item-width="layout_rolling_item_width(vss.config)"
                                                            :item-margin="layout_rolling_item_margin(vss.config)"
                                                            :autoplay="layout_rolling_is_auto_play(vss.config)"
                                                            :interval="layout_rolling_interval(vss.config)"
                                                            :show-dots="layout_rolling_is_nav_dot(vss.config)"
                                                            :roll="layout_rolling_value(vss.config)"
                                                            :nav-dot-ent="layout_frontend_cfg(vss.config, 'nav_dot_ent', '')"
                                                            :count="(vss.config.data_list || []).length">
                                                            <view
                                                                v-for="(item, index2dtg) in vss.config.data_list"
                                                                :key="index2dtg"
                                                                class="module-item layout-rolling-item"
                                                                :style="layout_rolling_item_style(vss.config)"
                                                                @tap="layout_url_event"
                                                                :data-value="item.url || ''">
                                                                <view
                                                                :class="'module-images-overlay-host ' + vss.config.frontend_config.media_fixed.media_container_ent"
                                                                :style="vss.config.frontend_config.media_fixed.media_container_style">
                                                                    <image :src="item.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                                    <view v-if="layout_images_overlay_item_has(item)" :class="'module-images-overlay layout-overlay-pos-' + layout_images_overlay_pos(vss.config)" :style="layout_frontend_cfg(vss.config, 'overlay_style', '')">
                                                                        <view v-if="(item.title || '') !== ''" class="images-overlay-title" :style="layout_frontend_cfg(vss.config, 'title_style', '')">{{ item.title }}</view>
                                                                        <view v-if="(item.desc || '') !== ''" class="images-overlay-desc" :style="layout_frontend_cfg(vss.config, 'desc_style', '')">{{ item.desc }}</view>
                                                                        <view v-if="(item.button || '') !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                            <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')" @tap.stop="layout_url_event" :data-value="item.url || ''">
                                                                                <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                                <text>{{ item.button }}</text>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </layout-rolling>
                                                    </block>
                                                    <block v-else-if="vss.config.view_list_show_style == 'list'">
                                                        <!-- 列表 -->
                                                        <view :class="'module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                            <view v-for="(item, index2dtl) in vss.config.data_list" :key="index2dtl" class="item">
                                                                <view class="module-item" :style="layout_item_card_style(vss.config)">
                                                                    <view
                                                                    :class="'module-images-overlay-host ' + vss.config.frontend_config.media_fixed.media_container_ent"
                                                                    :style="vss.config.frontend_config.media_fixed.media_container_style" @tap="layout_url_event" :data-value="item.url || ''">
                                                                        <image :src="item.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                                        <view v-if="layout_images_overlay_item_has(item)" :class="'module-images-overlay layout-overlay-pos-' + layout_images_overlay_pos(vss.config)" :style="layout_frontend_cfg(vss.config, 'overlay_style', '')">
                                                                            <view v-if="(item.title || '') !== ''" class="images-overlay-title" :style="layout_frontend_cfg(vss.config, 'title_style', '')">{{ item.title }}</view>
                                                                            <view v-if="(item.desc || '') !== ''" class="images-overlay-desc" :style="layout_frontend_cfg(vss.config, 'desc_style', '')">{{ item.desc }}</view>
                                                                            <view v-if="(item.button || '') !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                                <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')" @tap.stop="layout_url_event" :data-value="item.url || ''">
                                                                                    <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                                    <text>{{ item.button }}</text>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </block>
                                                    <block v-if="vss.config.view_list_show_style == 'routine'">
                                                        <view class="layout-banner" :class="'is-' + layout_banner_motion(vss.config) + (layout_banner_motion(vss.config) == 'flip' && vss.config.carousel_flip_dir == 'y' ? ' is-flip-y' : '') + layout_banner_dir_class(vss.config) + ' is-pos-' + layout_banner_pos(vss.config)" :style="layout_banner_inset_style(vss.config)">
                                                            <view v-if="layout_banner_motion(vss.config) == 'slide'" class="layout-banner-slide" :class="layout_banner_slide_mirror(vss.config)">
                                                            <swiper
                                                            class="layout-banner-swiper"
                                                            :class="layout_screen_h_class(vss.config)"
                                                            :key="layout_banner_motion_dir(vss.config)"
                                                            :indicator-dots="false"
                                                            :vertical="layout_banner_slide_vertical(vss.config)"
                                                            :autoplay="layout_banner_auto(vss.config) && (vss.config.data_list || []).length > 1"
                                                            :interval="layout_banner_interval(vss.config)"
                                                            :duration="layout_banner_speed(vss.config)"
                                                            :circular="circular"
                                                            :current="layout_banner_at(index, indexchn, indexlay)"
                                                            @change="layout_banner_change(index, indexchn, indexlay, $event)"
                                                            :style="layout_banner_box_style(vss.config)">
                                                                <block v-for="(item, index2dtm) in vss.config.data_list" :key="index2dtm">
                                                                    <swiper-item>
                                                                        <view class="module-images-overlay-host layout-banner-slide-host">
                                                                            <image :src="item.images" mode="aspectFill" class="layout-banner-image" :style="layout_banner_image_style(vss.config)"
                                                                            @tap="layout_url_event" :data-value="item.url || ''"></image>
                                                                            <view v-if="layout_images_overlay_item_has(item)" :class="'module-images-overlay layout-overlay-pos-' + layout_images_overlay_pos(vss.config)" :style="layout_frontend_cfg(vss.config, 'overlay_style', '')">
                                                                                <view v-if="(item.title || '') !== ''" class="images-overlay-title" :style="layout_frontend_cfg(vss.config, 'title_style', '')">{{ item.title }}</view>
                                                                                <view v-if="(item.desc || '') !== ''" class="images-overlay-desc" :style="layout_frontend_cfg(vss.config, 'desc_style', '')">{{ item.desc }}</view>
                                                                                <view v-if="(item.button || '') !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                                    <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')" @tap.stop="layout_url_event" :data-value="item.url || ''">
                                                                                        <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                                        <text>{{ item.button }}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </swiper-item>
                                                                </block>
                                                            </swiper>
                                                            </view>
                                                            <view v-else class="layout-banner-stage" :class="layout_screen_h_class(vss.config)" :style="layout_banner_box_style(vss.config)">
                                                                <image v-for="(item, index2dtm) in vss.config.data_list" :key="index2dtm" :src="item.images" mode="aspectFill"
                                                                :class="layout_banner_slide_class(index, indexchn, indexlay, index2dtm) + ' layout-banner-image'"
                                                                :style="layout_banner_image_style(vss.config) + layout_banner_motion_style(vss.config)"
                                                                @tap="layout_url_event" :data-value="item.url || ''"></image>
                                                            </view>
                                                            <view v-if="layout_banner_nav(vss.config) == 'number' && (vss.config.data_list || []).length > 1" class="layout-banner-fraction" :style="layout_banner_fraction_style(vss.config)" @tap.stop="layout_banner_pick(index, indexchn, indexlay, (layout_banner_at(index, indexchn, indexlay) + 1) % (vss.config.data_list || []).length)">
                                                                <text class="cur" :style="layout_banner_fraction_cur_style(vss.config)">{{ layout_banner_at(index, indexchn, indexlay) + 1 }}</text>
                                                                <text>/{{ (vss.config.data_list || []).length }}</text>
                                                            </view>
                                                            <view v-else-if="layout_banner_nav(vss.config) == 'progress' && (vss.config.data_list || []).length > 1" :id="'banner-progress-' + index + '-' + indexchn + '-' + indexlay" class="layout-banner-progress" :class="layout_banner_side(vss.config) ? 'is-vertical' : ''" :style="layout_banner_progress_track_style(vss.config)">
                                                                <view v-for="(item, bi) in vss.config.data_list" :key="bi" class="layout-banner-progress-seg" :class="bi < layout_banner_at(index, indexchn, indexlay) ? 'is-done' : (bi === layout_banner_at(index, indexchn, indexlay) ? 'is-on' : '')" @tap.stop="layout_banner_pick(index, indexchn, indexlay, bi)">
                                                                    <view class="layout-banner-progress-fill" :class="bi === layout_banner_at(index, indexchn, indexlay) && layout_banner_auto(vss.config) ? 'is-run' : ''"></view>
                                                                </view>
                                                            </view>
                                                            <view v-else-if="layout_banner_nav(vss.config) != 'none' && (vss.config.data_list || []).length > 1" class="layout-banner-dots" :class="'is-' + layout_banner_nav(vss.config) + (layout_banner_side(vss.config) && layout_banner_nav(vss.config) == 'line' ? ' is-vertical' : '')">
                                                                <view v-for="(item, bi) in vss.config.data_list" :key="bi" class="layout-banner-dot" :class="layout_banner_at(index, indexchn, indexlay) == bi ? 'active' : ''" :style="layout_banner_dot_style(vss.config, layout_banner_at(index, indexchn, indexlay) == bi)" @tap.stop="layout_banner_pick(index, indexchn, indexlay, bi)">
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </block>
                                                </block>
                                                <!-- 图文 -->
                                                <block v-else-if="vss.value == 'images-text'">
                                                    <block v-if="vss.config.view_list_show_style == 'rolling'">
                                                        <layout-rolling
                                                            :item-width="layout_rolling_item_width(vss.config)"
                                                            :item-margin="layout_rolling_item_margin(vss.config)"
                                                            :autoplay="layout_rolling_is_auto_play(vss.config)"
                                                            :interval="layout_rolling_interval(vss.config)"
                                                            :show-dots="layout_rolling_is_nav_dot(vss.config)"
                                                            :roll="layout_rolling_value(vss.config)"
                                                            :nav-dot-ent="layout_frontend_cfg(vss.config, 'nav_dot_ent', '')"
                                                            :count="(vss.config.data_list || []).length">
                                                            <view
                                                                v-for="(item, index2twg) in vss.config.data_list"
                                                                :key="index2twg"
                                                                :class="layout_module_item_class(vss.config, 'layout-rolling-item')"
                                                                :style="layout_rolling_item_style(vss.config)"
                                                                @tap="layout_url_event"
                                                                :data-value="item.url || ''">
                                                                <view v-if="(item.images || null) != null" class="module-images-overlay-host" :class="vss.config.frontend_config.media_fixed.media_container_ent" :style="vss.config.frontend_config.media_fixed.media_container_style">
                                                                    <image :src="item.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                                </view>
                                                                <view v-if="(item.title || null) != null || (item.desc || null) != null || (item.button || null) != null" class="item-info" :style="layout_item_info_style(vss.config)">
                                                                    <view v-if="(item.title || null) != null" class="images-text-title" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twg] || null) != null && (vss.config.frontend_config.item_field_style[index2twg]['title'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twg]['title'] : ''">{{item.title}}</view>
                                                                    <view v-if="(item.desc || null) != null" class="images-text-desc" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twg] || null) != null && (vss.config.frontend_config.item_field_style[index2twg]['desc'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twg]['desc'] : ''">{{item.desc}}</view>
                                                                    <view v-if="(item.button || null) != null && item.button !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                        <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')">
                                                                            <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                            <text>{{item.button}}</text>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </layout-rolling>
                                                    </block>
                                                    <block v-if="vss.config.view_list_show_style == 'leftright'">
                                                        <!-- 左图右文 -->
                                                        <view :class="'module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                            <view v-for="(item, index2twzy) in vss.config.data_list" :key="index2twzy" class="item">
                                                                <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.url || ''">
                                                                    <view v-if="(item.images || null) != null" class="fl module-images-overlay-host" :class="vss.config.frontend_config.media_fixed.media_container_ent" :style="vss.config.frontend_config.media_fixed.media_container_style">
                                                                        <image :src="item.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                                    </view>
                                                                    <view v-if="(item.title || null) != null || (item.desc || null) != null || (item.button || null) != null" class="item-info fl" :style="layout_item_info_style(vss.config, layout_frontend_cfg(vss.config, 'item_right_style', ''))">
                                                                        <view v-if="(item.title || null) != null" class="images-text-title" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twzy] || null) != null && (vss.config.frontend_config.item_field_style[index2twzy]['title'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twzy]['title'] : ''">{{item.title}}</view>
                                                                        <view v-if="(item.desc || null) != null" class="images-text-desc" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twzy] || null) != null && (vss.config.frontend_config.item_field_style[index2twzy]['desc'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twzy]['desc'] : ''">{{item.desc}}</view>
                                                                        <view v-if="(item.button || null) != null && item.button !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                            <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')">
                                                                                <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                                <text>{{item.button}}</text>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </block>
                                                    <block v-if="vss.config.view_list_show_style == 'updown'">
                                                        <!-- 默认上图下文 -->
                                                        <view :class="'module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                            <view v-for="(item, index2twsx) in vss.config.data_list" :key="index2twsx" class="item">
                                                                <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.url || ''">
                                                                    <view v-if="(item.images || null) != null" class="module-images-overlay-host" :class="vss.config.frontend_config.media_fixed.media_container_ent" :style="vss.config.frontend_config.media_fixed.media_container_style">
                                                                        <image :src="item.images" :mode="layout_media_image_mode(vss.config.frontend_config.media_fixed)" :class="layout_media_image_class(vss.config.frontend_config.media_fixed, 'image')" :style="layout_media_image_style(vss.config.frontend_config.media_fixed)" class="image"></image>
                                                                    </view>
                                                                    <view v-if="(item.title || null) != null || (item.desc || null) != null || (item.button || null) != null" class="item-info" :style="layout_item_info_style(vss.config)">
                                                                        <view v-if="(item.title || null) != null" class="images-text-title" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twsx] || null) != null && (vss.config.frontend_config.item_field_style[index2twsx]['title'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twsx]['title'] : ''">{{item.title}}</view>
                                                                        <view v-if="(item.desc || null) != null" class="images-text-desc" :style="((vss.config.frontend_config.item_field_style || null) != null && (vss.config.frontend_config.item_field_style[index2twsx] || null) != null && (vss.config.frontend_config.item_field_style[index2twsx]['desc'] || null) != null) ? vss.config.frontend_config.item_field_style[index2twsx]['desc'] : ''">{{item.desc}}</view>
                                                                        <view v-if="(item.button || null) != null && item.button !== ''" class="images-text-btn-wrap" :style="layout_frontend_cfg(vss.config, 'button_align_style', '')">
                                                                            <view class="images-text-btn" :style="layout_frontend_cfg(vss.config, 'button_style', '')">
                                                                                <view v-if="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')" class="layout-bg-image-layer" :style="layout_frontend_cfg(vss.config, 'button_bg_image_style', '')"></view>
                                                                                <text>{{item.button}}</text>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </block>
                                                </block>
                                                <!-- 图片魔方（新网格：density/gap/start-end + media_fixed） -->
                                                <block v-else-if="vss.value == 'images-magic-cube'">
                                                    <view v-if="layout_magic_cube_is_grid(vss.config)" class="layout-module-images-magic-cube layout-module-images-magic-cube-grid" :class="'layout-module-images-magic-cube-' + (vss.config.view_list_show_style || '')" :style="layout_magic_cube_grid_style(vss.config)">
                                                        <block v-for="(item, mci) in (vss.config.data_list || [])" :key="mci">
                                                            <view v-if="item && item.images && item.start && item.end" class="item-module-magic-cube" :style="layout_magic_cube_item_style(item)">
                                                                <view class="item-module-magic-cube-link module-images-overlay-host" :class="layout_media_fixed_cfg(vss.config, 'media_container_ent', '')" :style="layout_media_fixed_cfg(vss.config, 'media_container_style', '')" :data-value="item.url || ''" @tap="layout_url_event">
                                                                    <image :src="item.images" :mode="layout_magic_cube_image_mode(layout_media_fixed(vss.config))" :class="layout_magic_cube_image_class(layout_media_fixed(vss.config))" :style="layout_media_fixed_cfg(vss.config, 'media_container_style', '')" class="image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                    </view>
                                                    <!-- 旧预设兜底（无 start/end 的历史数据） -->
                                                    <view v-else :class="'oh layout-module-images-magic-cube layout-module-images-magic-cube-'+vss.config.view_list_show_style+' '+(vss.config.frontend_config.list_ent || '')">
                                                        <block v-if="vss.config.view_list_show_style == 'g1'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'v2'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'v3'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'v4'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[3] || ''">
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'h2'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'h3'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'h4'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[3] || ''">
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lr12'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lr13'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lr21'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lr31'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'tb12'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                    <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                    <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'tb13'">
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                    <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                    <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[3] || ''">
                                                                    <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'tb21'">
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                    <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                    <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'tb31'">
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                    <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                    <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                    <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                            <view class="item-module-magic-cube" :style="vss.config.frontend_config.item_style[3] || ''">
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lrv2h2'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'lrh2v2'">
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                                <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fl" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                            <view class="fr" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                    <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-if="vss.config.view_list_show_style == 'g4'">
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[0] || ''">
                                                                    <view :data-value="vss['config']['data_list'][0]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][0]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[1] || ''">
                                                                    <view :data-value="vss['config']['data_list'][1]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][1]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                            <view class="oh">
                                                                <view class="fl" :style="vss.config.frontend_config.item_style[2] || ''">
                                                                    <view :data-value="vss['config']['data_list'][2]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][2]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                                <view class="fr" :style="vss.config.frontend_config.item_style[3] || ''">
                                                                    <view :data-value="vss['config']['data_list'][3]['url'] || ''" @tap="layout_url_event" class="dis-block oh" :style="vss.config.frontend_config.images_style || ''">
                                                                        <image :src="vss['config']['data_list'][3]['images']" mode="widthFix" class="dis-block wh-auto image"></image>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                    </view>
                                                </block>
                                                <!-- 视频（无盒高度时去掉 height:100%/铺满塌陷，与图片同逻辑） -->
                                                <!-- 数据魔方：格子同图片魔方，每块可放图片/视频/商品/文章/富文本/自定义 -->
                                                <block v-else-if="vss.value == 'data-magic-cube'">
                                                    <view v-if="layout_magic_cube_is_grid(vss.config)" class="layout-module-images-magic-cube layout-module-data-magic-cube layout-module-images-magic-cube-grid" :class="'layout-module-images-magic-cube-' + (vss.config.view_list_show_style || '')" :style="layout_magic_cube_grid_style(vss.config)">
                                                        <block v-for="(item, mci) in (vss.config.data_list || [])" :key="mci">
                                                            <view v-if="item && item.start && item.end" class="item-module-magic-cube item-data-magic" :style="layout_magic_cube_item_style(item)">
                                                                <block v-if="(item.data_type || 'images') == 'video'">
                                                                    <video v-if="item.video" :class="layout_data_magic_video_class(item, vss.config)" :src="item.video" :poster="item.images || ''" controls :object-fit="layout_data_magic_video_fit(item, vss.config)" :style="layout_data_magic_media_style(item, vss.config)"></video>
                                                                    <image v-else-if="item.images" :src="item.images" :mode="layout_magic_cube_image_mode(layout_data_magic_media(item, vss.config))" :class="layout_magic_cube_image_class(layout_data_magic_media(item, vss.config))" class="image" :style="layout_data_magic_media_style(item, vss.config)"></image>
                                                                </block>
                                                                <view v-else-if="item.data_type == 'goods'" class="data-magic-module" :class="layout_data_magic_list_config(item, 'goods').view_list_show_style == 'rolling' ? 'is-rolling' : 'is-list'" :style="layout_data_magic_module_style(item)">
                                                                    <scroll-view v-if="layout_data_magic_list_config(item, 'goods').view_list_show_style != 'rolling'" scroll-y :show-scrollbar="false" class="data-magic-list-scroll" style="flex:1 1 auto;width:100%;height:0;min-height:0;">
                                                                        <layout-goods-list :config="layout_data_magic_list_config(item, 'goods')" :list="item.goods_list || item.goods_items || []" :currency-symbol="currency_symbol" image-fit="aspectFill" :fit-view="true"></layout-goods-list>
                                                                    </scroll-view>
                                                                    <layout-goods-list v-else :config="layout_data_magic_list_config(item, 'goods')" :list="item.goods_list || item.goods_items || []" :currency-symbol="currency_symbol" image-fit="aspectFill" :fit-view="true"></layout-goods-list>
                                                                </view>
                                                                <view v-else-if="item.data_type == 'article'" class="data-magic-module module-article-content" :class="layout_data_magic_list_config(item, 'article').view_list_show_style == 'rolling' ? 'is-rolling' : 'is-list'" :style="layout_data_magic_module_style(item)">
                                                                    <block v-if="layout_data_magic_list_config(item, 'article').view_list_show_style == 'rolling'">
                                                                        <layout-rolling
                                                                            :fit-view="true"
                                                                            :item-width="layout_rolling_item_width(layout_data_magic_list_config(item, 'article'))"
                                                                            :item-margin="layout_rolling_item_margin(layout_data_magic_list_config(item, 'article'))"
                                                                            :autoplay="layout_rolling_is_auto_play(layout_data_magic_list_config(item, 'article'))"
                                                                            :interval="layout_rolling_interval(layout_data_magic_list_config(item, 'article'))"
                                                                            :show-dots="layout_rolling_is_nav_dot(layout_data_magic_list_config(item, 'article'))"
                                                                            :roll="layout_rolling_value(layout_data_magic_list_config(item, 'article'))"
                                                                            :nav-dot-ent="layout_frontend_cfg(layout_data_magic_list_config(item, 'article'), 'nav_dot_ent', '')"
                                                                            :count="(item.article_list || item.article_items || []).length">
                                                                            <view v-for="(a, ai) in (item.article_list || item.article_items || [])" :key="ai" :class="layout_module_item_class(layout_data_magic_list_config(item, 'article'), 'layout-rolling-item')" :style="layout_dmc_roll_item_style(layout_data_magic_list_config(item, 'article'))" :data-value="a.article_url || a.url || ''" @tap="layout_url_event">
                                                                                <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_cover || 0) == 1 && (a.cover || a.images)" class="dmc-roll-photo" :style="layout_dmc_roll_image_style()">
                                                                                    <image :src="a.cover || a.images" mode="aspectFill" class="dmc-photo-img" :style="layout_dmc_roll_image_style()"></image>
                                                                                </view>
                                                                                <view class="item-info" :style="layout_item_info_style(layout_data_magic_list_config(item, 'article'))"><view v-if="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))" class="layout-bg-image-layer" :style="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))"></view>
                                                                                    <view :class="article_meta_class(layout_data_magic_list_config(item, 'article'))">
                                                                                        <view :class="article_title_class(layout_data_magic_list_config(item, 'article'))" :style="article_title_style(layout_data_magic_list_config(item, 'article'), a)">{{a.title}}</view>
                                                                                        <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1 || (layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_time_font_size', 'article_time_color')">{{a.add_time || ''}}</view>
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">
                                                                                                <iconfont name="icon-eye" :size="article_access_icon_size(layout_data_magic_list_config(item, 'article'))" :color="article_access_icon_color(layout_data_magic_list_config(item, 'article'))" propContainerDisplay="inline-flex"></iconfont>
                                                                                                <text class="module-article-access-num" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">{{a.access_count || 0}}</text>
                                                                                            </view>
                                                                                        </view>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </layout-rolling>
                                                                    </block>
                                                                    <scroll-view v-else scroll-y :show-scrollbar="false" class="data-magic-list-scroll" style="flex:1 1 auto;width:100%;height:0;min-height:0;">
                                                                    <view v-if="layout_data_magic_list_config(item, 'article').view_list_show_style == 'leftright'" :class="'module-article-content module-list-content is-leftright ' + layout_frontend_cfg(layout_data_magic_list_config(item, 'article'), 'list_ent', 'module-list-sm-1')" :style="layout_list_content_style(layout_data_magic_list_config(item, 'article'))">
                                                                        <view v-for="(a, ai) in (item.article_list || item.article_items || [])" :key="ai" class="item">
                                                                            <view :class="layout_module_item_class(layout_data_magic_list_config(item, 'article'))" :style="layout_item_card_style(layout_data_magic_list_config(item, 'article'))" :data-value="a.article_url || a.url || ''" @tap="layout_url_event">
                                                                                <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_cover || 0) == 1 && (a.cover || a.images)" class="fl" :style="layout_data_magic_media_style(item, vss.config) || 'width:72px;height:72px;'">
                                                                                    <image :src="a.cover || a.images" mode="aspectFill" class="image" :style="layout_data_magic_media_style(item, vss.config) || 'width:72px;height:72px;'"></image>
                                                                                </view>
                                                                                <view class="item-info fl" :style="layout_item_info_style(layout_data_magic_list_config(item, 'article'), (layout_data_magic_list_config(item, 'article').frontend_config || {}).item_right_style || 'margin-left:10px;width:calc(100% - 82px);')"><view v-if="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))" class="layout-bg-image-layer" :style="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))"></view>
                                                                                    <view :class="article_meta_class(layout_data_magic_list_config(item, 'article'))">
                                                                                        <view :class="article_title_class(layout_data_magic_list_config(item, 'article'))" :style="article_title_style(layout_data_magic_list_config(item, 'article'), a)">{{a.title}}</view>
                                                                                        <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1 || (layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_time_font_size', 'article_time_color')">{{a.add_time || ''}}</view>
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">
                                                                                                <iconfont name="icon-eye" :size="article_access_icon_size(layout_data_magic_list_config(item, 'article'))" :color="article_access_icon_color(layout_data_magic_list_config(item, 'article'))" propContainerDisplay="inline-flex"></iconfont>
                                                                                                <text class="module-article-access-num" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">{{a.access_count || 0}}</text>
                                                                                            </view>
                                                                                        </view>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                    <view v-else :class="'module-article-content module-list-content ' + layout_frontend_cfg(layout_data_magic_list_config(item, 'article'), 'list_ent', 'module-list-sm-1 module-list-md-2 module-list-lg-2')" :style="layout_list_content_style(layout_data_magic_list_config(item, 'article'))">
                                                                        <view v-for="(a, ai) in (item.article_list || item.article_items || [])" :key="ai" class="item">
                                                                            <view :class="layout_module_item_class(layout_data_magic_list_config(item, 'article'))" :style="layout_item_card_style(layout_data_magic_list_config(item, 'article'))" :data-value="a.article_url || a.url || ''" @tap="layout_url_event">
                                                                                <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_cover || 0) == 1 && (a.cover || a.images)" class="dmc-list-photo" :data-cell="mci" :style="layout_dmc_list_box_style(mci)">
                                                                                    <image :src="a.cover || a.images" mode="aspectFill" class="dmc-photo-img" :style="layout_dmc_list_img_style(mci)"></image>
                                                                                </view>
                                                                                <view class="item-info" :style="layout_item_info_style(layout_data_magic_list_config(item, 'article'))"><view v-if="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))" class="layout-bg-image-layer" :style="layout_item_info_bg_style(layout_data_magic_list_config(item, 'article'))"></view>
                                                                                    <view :class="article_meta_class(layout_data_magic_list_config(item, 'article'))">
                                                                                        <view :class="article_title_class(layout_data_magic_list_config(item, 'article'))" :style="article_title_style(layout_data_magic_list_config(item, 'article'), a)">{{a.title}}</view>
                                                                                        <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1 || (layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_time_font_size', 'article_time_color')">{{a.add_time || ''}}</view>
                                                                                            <view v-if="(layout_data_magic_list_config(item, 'article').article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">
                                                                                                <iconfont name="icon-eye" :size="article_access_icon_size(layout_data_magic_list_config(item, 'article'))" :color="article_access_icon_color(layout_data_magic_list_config(item, 'article'))" propContainerDisplay="inline-flex"></iconfont>
                                                                                                <text class="module-article-access-num" :style="article_meta_style(layout_data_magic_list_config(item, 'article'), 'article_access_font_size', 'article_access_color')">{{a.access_count || 0}}</text>
                                                                                            </view>
                                                                                        </view>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                    </scroll-view>
                                                                </view>
                                                                <view v-else-if="item.data_type == 'rich-text' || item.data_type == 'html' || item.data_type == 'custom'" class="data-magic-html">
                                                                    <mp-html :content="item.content || ''" />
                                                                </view>
                                                                <view v-else class="item-module-magic-cube-link module-images-overlay-host" :class="(layout_data_magic_media(item, vss.config) || {}).media_container_ent || ''" :style="layout_data_magic_media_style(item, vss.config)" :data-value="item.url || ''" @tap="layout_url_event">
                                                                    <image v-if="item.images" :src="item.images" :mode="layout_magic_cube_image_mode(layout_data_magic_media(item, vss.config))" :class="layout_magic_cube_image_class(layout_data_magic_media(item, vss.config))" :style="layout_data_magic_media_style(item, vss.config)" class="image"></image>
                                                                </view>
                                                            </view>
                                                        </block>
                                                    </view>
                                                </block>
                                                <block v-else-if="vss.value == 'video'">
                                                    <view
                                                    :class="'module-video-content ' + layout_media_fixed_cfg(vss.config, 'media_container_ent', '')"
                                                    :style="layout_media_image_style(layout_media_fixed(vss.config))">
                                                        <video
                                                        class="video"
                                                        :src="vss.config.video"
                                                        :autoplay="false"
                                                        :show-center-play-btn="true"
                                                        :controls="true"
                                                        :show-play-btn="true"
                                                        :enable-progress-gesture="false"
                                                        :show-fullscreen-btn="true"
                                                        :show-mute-btn="true"
                                                        :object-fit="layout_media_video_object_fit(layout_media_fixed(vss.config))"
                                                        :poster="(vss.config.content_images || null) != null ? vss.config.content_images : ''"
                                                        :class="layout_media_image_class(layout_media_fixed(vss.config), 'video')"
                                                        :style="layout_media_video_style(layout_media_fixed(vss.config))">
                                                        </video>
                                                    </view>
                                                </block>
                                                <!-- 商品 -->
                                                <block v-else-if="vss.value == 'goods'">
                                                    <layout-goods-list :config="vss.config" :list="vss.config.data_list" :currency-symbol="currency_symbol"></layout-goods-list>
                                                </block>
                                                <!-- 商品选项卡 -->
                                                <block v-else-if="vss.value == 'goods-tabs'">
                                                    <view :class="'module-goods-tabs module-goods-tabs-' + layout_goods_tabs_style(vss.config)" :style="layout_goods_tabs_vars(vss.config)">
                                                        <view class="module-goods-tabs-body">
                                                        <scroll-view scroll-x :show-scrollbar="false" :scroll-with-animation="true" :scroll-into-view="layout_goods_tabs_into(index, indexchn, indexlay)" class="module-goods-tabs-nav">
                                                            <view class="module-goods-tabs-nav-row">
                                                                <view v-for="(tab, ti) in layout_goods_tabs(vss.config)" :key="ti" :id="layout_goods_tabs_item_id(index, indexchn, indexlay, ti)" class="module-goods-tabs-item" :class="layout_goods_tabs_on(index, indexchn, indexlay, ti) ? 'active' : ''" :style="layout_goods_tab_name_style(tab)" @tap="layout_goods_tabs_switch" :data-key="index + '-' + indexchn + '-' + indexlay" :data-index="ti">{{tab.name}}</view>
                                                            </view>
                                                        </scroll-view>
                                                        <view class="module-goods-tabs-panels">
                                                        <block v-if="layout_goods_tab_list(vss.config, index, indexchn, indexlay).length > 0">
                                                        <block v-if="vss.config.view_list_show_style == 'rolling'">
                                                            <view class="module-goods-content">
                                                                <layout-rolling
                                                                    :item-width="layout_rolling_item_width(vss.config)"
                                                                    :item-margin="layout_rolling_item_margin(vss.config)"
                                                                    :autoplay="layout_rolling_is_auto_play(vss.config)"
                                                                    :interval="layout_rolling_interval(vss.config)"
                                                                    :show-dots="layout_rolling_is_nav_dot(vss.config)"
                                                            :roll="layout_rolling_value(vss.config)"
                                                                    :nav-dot-ent="layout_frontend_cfg(vss.config, 'nav_dot_ent', '')"
                                                                        :count="layout_goods_tab_list(vss.config, index, indexchn, indexlay).length">
                                                                        <view v-for="(item, gi) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)" :key="gi" :class="layout_module_item_class(vss.config, 'layout-rolling-item')" :style="layout_rolling_item_style(vss.config)" @tap="layout_url_event" :data-value="item.goods_url || ''">
                                                                            <view :class="layout_media_fixed_cfg(vss.config, 'media_container_ent', '')" :style="layout_media_fixed_cfg(vss.config, 'media_container_style', '')">
                                                                                <image :src="item.images" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))" class="image"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <block v-if="layout_goods_is_price_top(vss.config)">
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </layout-rolling>
                                                            </view>
                                                        </block>
                                                        <block v-else-if="vss.config.view_list_show_style == 'leftright'">
                                                                <view :class="'module-goods-content module-list-content is-leftright ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                    <view v-for="(item, gi) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)" :key="gi" class="item">
                                                                        <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.goods_url || ''">
                                                                        <view class="fl">
                                                                                <view :class="layout_media_fixed_cfg(vss.config, 'media_container_ent', '')" :style="layout_media_fixed_cfg(vss.config, 'media_container_style', '')">
                                                                                    <image :src="item.images" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))" class="image"></image>
                                                                            </view>
                                                                        </view>
                                                                            <view class="item-info fl" :style="layout_item_info_style(vss.config, layout_frontend_cfg(vss.config, 'item_right_style', ''))"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <block v-if="layout_goods_is_price_top(vss.config)">
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                            </block>
                                                                            <block v-else>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                                <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                </view>
                                                                            </block>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-else>
                                                                <view :class="'module-goods-content module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                    <view v-for="(item, gi) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)" :key="gi" class="item">
                                                                        <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.goods_url || ''">
                                                                            <view :class="layout_media_fixed_cfg(vss.config, 'media_container_ent', '')" :style="layout_media_fixed_cfg(vss.config, 'media_container_style', '')">
                                                                                <image :src="item.images" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))" class="image"></image>
                                                                            </view>
                                                                            <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                                <block v-if="layout_goods_is_price_top(vss.config)">
                                                                                    <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                                </block>
                                                                                <block v-else>
                                                                                    <view :class="'module-title ' + layout_goods_title_line_class(vss.config)" :style="layout_goods_title_style(vss.config)">{{item.title}}</view>
                                                                                    <view class="module-price-box" :style="layout_goods_price_align_style(vss.config)">
                                                                                        <text class="module-price"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_price_symbol_font_size', 'goods_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_price_font_size', 'goods_price_color')">{{layout_goods_sale_price(item)}}</text></text>
                                                                                        <text v-if="layout_goods_show_original(vss.config, item)" class="module-price-original" :style="layout_goods_original_margin_style(vss.config)"><text class="module-price-symbol" :style="layout_goods_text_style(vss.config, 'goods_original_price_symbol_font_size', 'goods_original_price_symbol_color')">{{currency_symbol}}</text><text class="module-price-num" :style="layout_goods_text_style(vss.config, 'goods_original_price_font_size', 'goods_original_price_color')">{{item.original_price}}</text></text>
                                                                                    </view>
                                                                                </block>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </block>
                                                        </block>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                <!-- 文章选项卡 -->
                                                <block v-else-if="vss.value == 'article-tabs'">
                                                    <view :class="'module-goods-tabs module-article-tabs module-goods-tabs-' + layout_goods_tabs_style(vss.config, 'article_tabs')" :style="layout_goods_tabs_vars(vss.config, 'article_tabs')">
                                                        <view class="module-goods-tabs-body">
                                                        <scroll-view scroll-x :show-scrollbar="false" :scroll-with-animation="true" :scroll-into-view="layout_goods_tabs_into(index, indexchn, indexlay)" class="module-goods-tabs-nav">
                                                            <view class="module-goods-tabs-nav-row">
                                                                <view v-for="(tab, ti) in layout_goods_tabs(vss.config)" :key="ti" :id="layout_goods_tabs_item_id(index, indexchn, indexlay, ti)" class="module-goods-tabs-item" :class="layout_goods_tabs_on(index, indexchn, indexlay, ti) ? 'active' : ''" :style="layout_goods_tab_name_style(tab)" @tap="layout_goods_tabs_switch" :data-key="index + '-' + indexchn + '-' + indexlay" :data-index="ti">{{tab.name}}</view>
                                                            </view>
                                                        </scroll-view>
                                                        <view class="module-goods-tabs-panels">
                                                    <block v-if="layout_goods_tab_list(vss.config, index, indexchn, indexlay).length > 0">
                                                        <block v-if="vss.config.view_list_show_style == 'rolling'">
                                                            <view class="module-article-content">
                                                                <layout-rolling
                                                                    :item-width="layout_rolling_item_width(vss.config)"
                                                                    :item-margin="layout_rolling_item_margin(vss.config)"
                                                                    :autoplay="layout_rolling_is_auto_play(vss.config)"
                                                                    :interval="layout_rolling_interval(vss.config)"
                                                                    :show-dots="layout_rolling_is_nav_dot(vss.config)"
                                                            :roll="layout_rolling_value(vss.config)"
                                                                    :nav-dot-ent="layout_frontend_cfg(vss.config, 'nav_dot_ent', '')"
                                                                    :count="layout_goods_tab_list(vss.config, index, indexchn, indexlay).length">
                                                                    <view
                                                                        v-for="(item, index2spa) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)"
                                                                        :key="index2spa"
                                                                        :class="layout_module_item_class(vss.config, 'layout-rolling-item')"
                                                                        :style="layout_rolling_item_style(vss.config)"
                                                                        @tap="layout_url_event"
                                                                        :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)"
                                                                        :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                        :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                            <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </layout-rolling>
                                                            </view>
                                                    </block>
                                                        <block v-else-if="vss.config.view_list_show_style == 'leftright'">
                                                            <!-- 左图右文 -->
                                                            <view :class="'module-article-content module-list-content is-leftright ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                <view v-for="(item, index2stal) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)" :key="index2stal" class="item">
                                                                    <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)" class="fl">
                                                                            <view
                                                                            :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                            :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                                <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                            </view>
                                                                        </view>
                                                                        <view class="item-info" :class="((vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)) ? 'fl' : ''" :style="layout_item_info_style(vss.config, ((vss.config.frontend_config || null) == null) ? '' : (vss.config.frontend_config.item_right_style || ''))"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-else>
                                                            <!-- 默认列表 -->
                                                            <view :class="'module-article-content module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                <view v-for="(item, index2sam) in layout_goods_tab_list(vss.config, index, indexchn, indexlay)" :key="index2sam" class="item">
                                                                    <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)"
                                                                        :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                        :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                            <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                    </block>
                                                        </view>
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 文章 -->
                                                <block v-else-if="vss.value == 'article'">
                                                    <block v-if="(vss.config.data_list || null) != null && vss.config.data_list.length > 0">
                                                        <block v-if="vss.config.view_list_show_style == 'rolling'">
                                                            <view class="module-article-content">
                                                                <layout-rolling
                                                                    :item-width="layout_rolling_item_width(vss.config)"
                                                                    :item-margin="layout_rolling_item_margin(vss.config)"
                                                                    :autoplay="layout_rolling_is_auto_play(vss.config)"
                                                                    :interval="layout_rolling_interval(vss.config)"
                                                                    :show-dots="layout_rolling_is_nav_dot(vss.config)"
                                                            :roll="layout_rolling_value(vss.config)"
                                                                    :nav-dot-ent="layout_frontend_cfg(vss.config, 'nav_dot_ent', '')"
                                                                    :count="(vss.config.data_list || []).length">
                                                                    <view
                                                                        v-for="(item, index2spa) in vss.config.data_list"
                                                                        :key="index2spa"
                                                                        :class="layout_module_item_class(vss.config, 'layout-rolling-item')"
                                                                        :style="layout_rolling_item_style(vss.config)"
                                                                        @tap="layout_url_event"
                                                                        :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)"
                                                                        :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                        :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                            <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </layout-rolling>
                                                            </view>
                                                        </block>
                                                        <block v-else-if="vss.config.view_list_show_style == 'leftright'">
                                                            <!-- 左图右文 -->
                                                            <view :class="'module-article-content module-list-content is-leftright ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                <view v-for="(item, index2stal) in vss.config.data_list" :key="index2stal" class="item">
                                                                    <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)" class="fl">
                                                                            <view
                                                                            :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                            :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                                <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                            </view>
                                                                        </view>
                                                                        <view class="item-info" :class="((vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)) ? 'fl' : ''" :style="layout_item_info_style(vss.config, ((vss.config.frontend_config || null) == null) ? '' : (vss.config.frontend_config.item_right_style || ''))"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                        <block v-else>
                                                            <!-- 默认列表 -->
                                                            <view :class="'module-article-content module-list-content ' + layout_frontend_cfg(vss.config, 'list_ent', '')" :style="layout_list_content_style(vss.config)">
                                                                <view v-for="(item, index2sam) in vss.config.data_list" :key="index2sam" class="item">
                                                                    <view :class="layout_module_item_class(vss.config)" :style="layout_item_card_style(vss.config)" @tap="layout_url_event" :data-value="item.article_url || item.url || ''">
                                                                        <view v-if="(vss.config.article_is_show_cover || 0) == 1 && (item.images || item.cover)"
                                                                        :class="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_ent"
                                                                        :style="((vss.config.frontend_config || null) == null || (vss.config.frontend_config.media_fixed || null) == null) ? '' : vss.config.frontend_config.media_fixed.media_container_style">
                                                                            <image :src="item.images || item.cover" :mode="layout_media_image_mode(layout_media_fixed(vss.config))" :class="layout_media_image_class(layout_media_fixed(vss.config), 'image')" :style="layout_media_image_style(layout_media_fixed(vss.config))"></image>
                                                                        </view>
                                                                        <view class="item-info" :style="layout_item_info_style(vss.config)"><view v-if="layout_item_info_bg_style(vss.config)" class="layout-bg-image-layer" :style="layout_item_info_bg_style(vss.config)"></view>
                                                                            <view :class="article_meta_class(vss.config)">
                                                                                <view :class="article_title_class(vss.config)" :style="article_title_style(vss.config, item)">{{item.title}}</view>
                                                                                <view v-if="(vss.config.article_is_show_time || 0) == 1 || (vss.config.article_is_show_access || 0) == 1" class="module-article-meta-row">
                                                                                    <view v-if="(vss.config.article_is_show_time || 0) == 1" class="module-article-time" :style="article_meta_style(vss.config, 'article_time_font_size', 'article_time_color')">{{item.add_time || ''}}</view>
                                                                                    <view v-if="(vss.config.article_is_show_access || 0) == 1" class="module-article-access" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">
                                                                                        <iconfont name="icon-eye" :size="article_access_icon_size(vss.config)" :color="article_access_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        <text class="module-article-access-num" :style="article_meta_style(vss.config, 'article_access_font_size', 'article_access_color')">{{item.access_count || 0}}</text>
                                                                                    </view>
                                                                                </view>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </block>
                                                    </block>
                                                </block>
                                                <!-- 标题 -->
                                                <block v-else-if="vss.value == 'title'">
                                                    <view :class="'module-title-content title-align-' + layout_title_align(vss.config)">
                                                        <view v-if="(vss.config.title_type || 'text') == 'image' && (vss.config.title_images || null) != null" class="title-main title-main-image" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title_main || null) != null) ? vss.config.frontend_config.style_title_main : ''">
                                                            <image :src="vss.config.title_images" mode="heightFix" class="title-main-img" :style="layout_title_image_style(vss.config)"></image>
                                                        </view>
                                                        <view v-else-if="(vss.config.title_type || 'text') == 'icon' && (vss.config.title_icon || null) != null" class="title-main title-main-icon" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title_main || null) != null) ? vss.config.frontend_config.style_title_main : ''">
                                                            <iconfont :name="'icon-' + vss.config.title_icon" :size="layout_title_icon_size(vss.config)" :color="vss.config.title_color || (((vss.config.frontend_config || null) != null && (vss.config.frontend_config.title_color || null) != null) ? vss.config.frontend_config.title_color : '')" propContainerDisplay="inline-flex"></iconfont>
                                                        </view>
                                                        <text v-else class="title-main" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title_main || null) != null) ? vss.config.frontend_config.style_title_main : ''">
                                                            {{vss.config.title}}
                                                        </text>
                                                        <text v-if="(vss.config.title_vice || null) != null" class="title-vice"
                                                        :style="vss.config.frontend_config.style_title_vice">
                                                            {{vss.config.title_vice}}
                                                        </text>
                                                        <view v-if="((vss.config.keywords_list || null) != null && vss.config.keywords_list.length > 0) || (vss.config.title_more || null) != null" class="title-side">
                                                            <view v-if="(vss.config.keywords_list || null) != null && vss.config.keywords_list.length > 0 && parseInt(vss.config.keywords_drop || 0) == 1" class="keywords-drop" @tap.stop="layout_keywords_open_list(vss.config.keywords_list, (vss.config.frontend_config || {}).style_keywords || '')">
                                                                <iconfont :name="layout_keywords_icon(vss.config)" :size="layout_keywords_icon_size(vss.config)" :color="layout_keywords_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                            </view>
                                                            <view v-else-if="(vss.config.keywords_list || null) != null && vss.config.keywords_list.length > 0" class="keywords-inline">
                                                                <text v-for="(wd, wi) in vss.config.keywords_list" :key="wi" class="keywords-inline-item" :style="layout_keywords_text_style(vss.config, wd)" @tap="layout_url_event" :data-value="wd.url || ''">{{wd.keywords}}</text>
                                                            </view>
                                                            <view v-if="(vss.config.title_more || null) != null" class="more-content">
                                                                <view
                                                                :style="vss.config.frontend_config.style_title_more" @tap="layout_url_event"
                                                                :data-value="vss.config.title_more_url || ''" class="more-content-inner">
                                                                    <text>{{vss.config.title_more}}</text>
                                                                    <iconfont v-if="layout_title_more_icon(vss.config)" :name="'icon-' + layout_title_more_icon(vss.config)" :size="layout_title_more_icon_size(vss.config)" :color="layout_title_more_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                                </view>
                                                            </view>
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 搜索 -->
                                                <block v-else-if="vss.value == 'search'">
                                                    <view v-if="layout_search_mobile_start(vss.config)" class="module-search-bar" :style="layout_search_bar_style(vss.config)" @tap="layout_search_start">
                                                        <iconfont v-if="layout_search_show_icon(vss.config)" :name="layout_search_icon_name(vss.config)" size="32rpx" :color="layout_search_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                        <view class="module-search-input" :style="layout_search_input_style(vss.config)">{{layout_search_placeholder(vss.config)}}</view>
                                                        <view v-if="layout_search_btn_kind(vss.config) == 'image'" class="module-search-btn" :style="layout_search_btn_style(vss.config)">
                                                            <image class="module-search-btn-img" :src="vss.config.content_button_images" mode="aspectFit"></image>
                                                        </view>
                                                        <view v-else-if="layout_search_btn_kind(vss.config) == 'icon'" class="module-search-btn" :style="layout_search_btn_style(vss.config)">
                                                            <iconfont :name="layout_search_btn_icon(vss.config)" size="28rpx" :color="layout_search_btn_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                        </view>
                                                        <view v-else-if="layout_search_btn_kind(vss.config) == 'text'" class="module-search-btn" :style="layout_search_btn_style(vss.config)">
                                                            <text>{{layout_search_btn_text(vss.config)}}</text>
                                                        </view>
                                                    </view>
                                                    <view v-else class="module-search-bar" :style="layout_search_bar_style(vss.config)">
                                                        <iconfont v-if="layout_search_show_icon(vss.config)" :name="layout_search_icon_name(vss.config)" size="32rpx" :color="layout_search_icon_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                        <input class="module-search-input" type="text" confirm-type="search" :placeholder="layout_search_placeholder(vss.config)" :placeholder-style="layout_search_input_style(vss.config)" :style="layout_search_input_style(vss.config)" :data-key="index + '-' + indexchn + '-' + indexlay" :data-search-app="vss.config.content_search_app || ''" @input="layout_search_input" @confirm="layout_search_submit" />
                                                        <view v-if="layout_search_btn_kind(vss.config) == 'image'" class="module-search-btn" :style="layout_search_btn_style(vss.config)" :data-key="index + '-' + indexchn + '-' + indexlay" :data-search-app="vss.config.content_search_app || ''" @tap="layout_search_submit">
                                                            <image class="module-search-btn-img" :src="vss.config.content_button_images" mode="aspectFit"></image>
                                                        </view>
                                                        <view v-else-if="layout_search_btn_kind(vss.config) == 'icon'" class="module-search-btn" :style="layout_search_btn_style(vss.config)" :data-key="index + '-' + indexchn + '-' + indexlay" :data-search-app="vss.config.content_search_app || ''" @tap="layout_search_submit">
                                                            <iconfont :name="layout_search_btn_icon(vss.config)" size="28rpx" :color="layout_search_btn_color(vss.config)" propContainerDisplay="inline-flex"></iconfont>
                                                        </view>
                                                        <view v-else-if="layout_search_btn_kind(vss.config) == 'text'" class="module-search-btn" :style="layout_search_btn_style(vss.config)" :data-key="index + '-' + indexchn + '-' + indexlay" :data-search-app="vss.config.content_search_app || ''" @tap="layout_search_submit">
                                                            <text>{{layout_search_btn_text(vss.config)}}</text>
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 优惠券 -->
                                                <block v-else-if="vss.value == 'coupon'">
                                                    <view :class="'layout-coupon is-theme-' + layout_coupon_theme(vss.config) + layout_coupon_show_class(vss.config)" :style="layout_coupon_wrap_style(vss.config)">
                                                        <view v-if="layout_coupon_list(vss.config).length == 0" class="layout-coupon-empty">{{layout_coupon_empty(vss.config)}}</view>
                                                        <block v-else>
                                                            <scroll-view v-if="layout_coupon_theme(vss.config) == 4" scroll-x :show-scrollbar="false" class="layout-coupon-track">
                                                                <view class="layout-coupon-hscroll-row" :style="layout_coupon_track_style(vss.config)">
                                                                    <view v-for="(cp, cp_index) in layout_coupon_list(vss.config)" :key="cp_index" :class="'layout-coupon-item' + (layout_coupon_off(cp) ? ' is-off' : '')" :style="layout_coupon_layer_style(vss.config, 'style_coupon_card_', 'coupon_card_bg') + layout_coupon_radius_style(vss.config) + layout_coupon_border_css(vss.config, 'style_coupon_card_') + layout_coupon_card_width_style(vss.config) + layout_coupon_padding_style(vss.config, 'style_coupon_card_') + layout_coupon_item_gap_style(vss.config, cp_index, false)" @tap="layout_url_event" :data-value="cp.url || ''">
                                                                        <text class="layout-coupon-type" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.type_name}}</text>
                                                                        <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', layout_coupon_color(cp)) + layout_coupon_price_width_style(vss.config)">
                                                                            <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                            <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                        </text>
                                                                        <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', '')">{{cp.name}}</text>
                                                                    </view>
                                                                </view>
                                                            </scroll-view>
                                                            <view v-if="layout_coupon_theme(vss.config) == 4" class="layout-coupon-claim" :style="layout_coupon_claim_style(vss.config)" @tap="layout_url_event" :data-value="vss.config.coupon_center_url || ''">
                                                                <view class="layout-coupon-claim-arc" :style="layout_coupon_claim_style(vss.config)"></view>
                                                                <text class="layout-coupon-claim-title" :style="layout_coupon_part_style(vss.config, 'coupon_strip_title', '#fff')">{{vss.config.coupon_strip_title}}</text>
                                                                <text class="layout-coupon-claim-desc" :style="layout_coupon_part_style(vss.config, 'coupon_strip_desc', '#fff')">{{vss.config.coupon_strip_desc}}</text>
                                                                <text class="layout-coupon-claim-btn" :style="layout_coupon_btn_style(vss.config, '#e23d3c', '#fff')">{{vss.config.coupon_claim_text}}</text>
                                                            </view>
                                                            <scroll-view v-if="layout_coupon_theme(vss.config) == 3 && layout_coupon_show_class(vss.config)" scroll-x :show-scrollbar="false" class="layout-coupon-hscroll">
                                                                <view class="layout-coupon-hscroll-row">
                                                                    <view v-for="(cp, cp_index) in layout_coupon_list(vss.config)" :key="cp_index" :class="'layout-coupon-item' + (layout_coupon_off(cp) ? ' is-off' : '')" :style="layout_coupon_shell_style(vss.config, cp) + layout_coupon_item_gap_style(vss.config, cp_index, false)" @tap="layout_url_event" :data-value="cp.url || ''">
                                                                        <view class="layout-coupon-main" :style="layout_coupon_main_style(vss.config)">
                                                                            <view class="layout-coupon-side" :style="'color:' + layout_coupon_price_color(vss.config, cp) + ';' + layout_coupon_split_style(vss.config, cp) + layout_coupon_price_width_style(vss.config)">
                                                                                <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', '')">
                                                                                    <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                    <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                                </text>
                                                                            </view>
                                                                            <view class="layout-coupon-copy">
                                                                                <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.name}}</text>
                                                                                <text class="layout-coupon-desc" :style="layout_coupon_part_style(vss.config, 'coupon_desc', '')">{{cp.desc}}</text>
                                                                                <text v-if="cp.limit_send_text" class="layout-coupon-limit" :style="layout_coupon_part_style(vss.config, 'coupon_desc', '')">{{cp.limit_send_text}}</text>
                                                                            </view>
                                                                        </view>
                                                                        <view class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '', '', layout_coupon_off(cp), false)"><view class="layout-coupon-btn-arc" :style="layout_coupon_btn_arc_style(vss.config, cp)"></view><text class="layout-coupon-btn-text">{{cp.status_operable_name}}</text></view>
                                                                    </view>
                                                                </view>
                                                            </scroll-view>
                                                            <scroll-view v-if="layout_coupon_theme(vss.config) != 4 && !(layout_coupon_theme(vss.config) == 3 && layout_coupon_show_class(vss.config))" scroll-x :show-scrollbar="false" :class="'layout-coupon-hscroll' + (layout_coupon_theme(vss.config) == 3 ? ' is-column' : '')">
                                                                <view :class="'layout-coupon-hscroll-row' + (layout_coupon_theme(vss.config) == 3 ? ' is-column' : '')">
                                                                <view v-for="(cp, cp_index) in layout_coupon_list(vss.config)" :key="cp_index" :class="'layout-coupon-item' + (layout_coupon_off(cp) ? ' is-off' : '')" :style="layout_coupon_shell_style(vss.config, cp) + layout_coupon_item_gap_style(vss.config, cp_index, layout_coupon_theme(vss.config) == 3)" @tap="layout_url_event" :data-value="cp.url || ''">
                                                                    <block v-if="layout_coupon_theme(vss.config) == 1">
                                                                        <view class="layout-coupon-face" :style="layout_coupon_face_style(vss.config, 'face1')">
                                                                            <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.name}}</text>
                                                                            <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', layout_coupon_color(cp)) + layout_coupon_price_width_style(vss.config)">
                                                                                <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                            </text>
                                                                        </view>
                                                                        <text class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, layout_coupon_color(cp), '#fff', layout_coupon_off(cp))">{{cp.status_operable_name}}</text>
                                                                    </block>
                                                                    <block v-else-if="layout_coupon_theme(vss.config) == 2">
                                                                        <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', layout_coupon_color(cp))">
                                                                            <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                            <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                        </text>
                                                                        <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', '')">{{cp.name}}</text>
                                                                        <text class="layout-coupon-desc" :style="layout_coupon_part_style(vss.config, 'coupon_desc', '')">{{cp.desc}}</text>
                                                                        <text class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '#fff', layout_coupon_color(cp), layout_coupon_off(cp))">{{cp.status_operable_name}}</text>
                                                                    </block>
                                                                    <block v-else-if="layout_coupon_theme(vss.config) == 3">
                                                                        <view class="layout-coupon-main" :style="layout_coupon_main_style(vss.config)">
                                                                            <view class="layout-coupon-side" :style="'color:' + layout_coupon_price_color(vss.config, cp) + ';' + layout_coupon_split_style(vss.config, cp) + layout_coupon_price_width_style(vss.config)">
                                                                                <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', '')">
                                                                                    <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                    <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                                </text>
                                                                            </view>
                                                                            <view class="layout-coupon-copy">
                                                                                <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.name}}</text>
                                                                                <text class="layout-coupon-desc" :style="layout_coupon_part_style(vss.config, 'coupon_desc', '')">{{cp.desc}}</text>
                                                                                <text v-if="cp.limit_send_text" class="layout-coupon-limit" :style="layout_coupon_part_style(vss.config, 'coupon_desc', '')">{{cp.limit_send_text}}</text>
                                                                            </view>
                                                                        </view>
                                                                        <view class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '', '', layout_coupon_off(cp), false)"><view class="layout-coupon-btn-arc" :style="layout_coupon_btn_arc_style(vss.config, cp)"></view><text class="layout-coupon-btn-text">{{cp.status_operable_name}}</text></view>
                                                                    </block>
                                                                    <block v-else-if="layout_coupon_theme(vss.config) == 5">
                                                                        <view class="layout-coupon-face" :style="layout_coupon_layer_style(vss.config, 'style_coupon_card_', '')">
                                                                            <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', layout_coupon_color(cp))">
                                                                                <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                            </text>
                                                                            <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.name}}</text>
                                                                        </view>
                                                                        <view class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '', layout_coupon_shell_color(vss.config, cp), layout_coupon_off(cp))">{{cp.status_operable_name}}</view>
                                                                    </block>
                                                                    <block v-else-if="layout_coupon_theme(vss.config) == 6">
                                                                        <view class="layout-coupon-face" :style="layout_coupon_layer_style(vss.config, 'style_coupon_mid_', '')">
                                                                            <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', layout_coupon_color(cp))">
                                                                                <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                            </text>
                                                                            <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', layout_coupon_color(cp))">{{cp.name}}</text>
                                                                        </view>
                                                                        <text class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '', '', layout_coupon_off(cp))">{{cp.status_operable_name}}</text>
                                                                    </block>
                                                                    <block v-else-if="layout_coupon_theme(vss.config) == 7">
                                                                        <view class="layout-coupon-copy" :style="layout_coupon_padding_style(vss.config, 'style_coupon_card_')">
                                                                            <text class="layout-coupon-price" :style="layout_coupon_part_style(vss.config, 'coupon_price', '')">
                                                                                <text v-if="cp.type == 1">{{cp.discount_value}}<text class="layout-coupon-unit">{{cp.type_unit}}</text></text>
                                                                                <text v-else><text class="layout-coupon-unit">{{cp.type_first}}</text>{{cp.discount_value}}</text>
                                                                            </text>
                                                                            <text class="layout-coupon-name" :style="layout_coupon_part_style(vss.config, 'coupon_name', '')">{{cp.name}}</text>
                                                                        </view>
                                                                        <view class="layout-coupon-btn" :style="layout_coupon_btn_style(vss.config, '', '', layout_coupon_off(cp)) + layout_coupon_split_style(vss.config, cp, 'left')">{{cp.status_operable_name}}</view>
                                                                    </block>
                                                                </view>
                                                                </view>
                                                            </scroll-view>
                                                        </block>
                                                    </view>
                                                </block>
                                                <!-- 热区：坐标相对图片层，随图等比缩放 -->
                                                <block v-else-if="vss.value == 'hot-zone' && (vss.config.images || null) != null">
                                                    <view class="module-hot-zone-media">
                                                        <image :src="vss.config.images" mode="widthFix" class="wh-auto dis-block" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.images_style || null) != null) ? vss.config.frontend_config.images_style : ''"></image>
                                                        <view
                                                            v-for="(hz, hz_index) in (vss.config.data_list || [])"
                                                            :key="hz_index"
                                                            class="module-hot-zone-item"
                                                            :style="'left:' + (hz.left || 0) + '%;top:' + (hz.top || 0) + '%;width:' + (hz.width || 0) + '%;height:' + (hz.height || 0) + '%;'"
                                                            @tap="layout_url_event"
                                                            :data-value="hz.url || ''"
                                                        ></view>
                                                    </view>
                                                </block>
                                                <!-- 公告 -->
                                                <block v-else-if="vss.value == 'notice'">
                                                    <view class="module-notice-content" :class="((vss.config.style_type || '') == 'text' && parseInt(vss.config.text_is_scroll || 0) != 1) ? 'notice-style-text' : ''">
                                                        <view v-if="(vss.config.title_type || 'text') == 'image' && (vss.config.title_images || null) != null" class="notice-title notice-title-image" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title || null) != null) ? vss.config.frontend_config.style_title : ''">
                                                            <image :src="vss.config.title_images" mode="heightFix" class="notice-title-img" :style="layout_notice_image_style(vss.config)"></image>
                                                        </view>
                                                        <view v-else-if="(vss.config.title_type || 'text') == 'icon' && (vss.config.title_icon || null) != null" class="notice-title notice-title-icon" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title || null) != null) ? vss.config.frontend_config.style_title : ''">
                                                            <iconfont :name="'icon-' + vss.config.title_icon" :size="layout_notice_icon_size(vss.config)" :color="vss.config.title_color || (((vss.config.frontend_config || null) != null && (vss.config.frontend_config.title_color || null) != null) ? vss.config.frontend_config.title_color : '')" propContainerDisplay="inline-flex"></iconfont>
                                                        </view>
                                                        <view v-else-if="(vss.config.title_type || 'text') == 'text' && (vss.config.title || null) != null && vss.config.title !== ''" class="notice-title" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_title || null) != null) ? vss.config.frontend_config.style_title : ''">{{vss.config.title}}</view>
                                                        <notice-marquee
                                                            v-if="(vss.config.style_type || '') == 'text' && parseInt(vss.config.text_is_scroll || 0) == 1"
                                                            :text="vss.config.content_text || ''"
                                                            :speed="vss.config.scroll_speed || 3"
                                                            :pxPerSec="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.marquee_px_per_sec || null) != null) ? vss.config.frontend_config.marquee_px_per_sec : 0"
                                                            :colorStyle="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_news || null) != null) ? vss.config.frontend_config.style_news : ''"
                                                        />
                                                        <view v-else-if="(vss.config.style_type || '') == 'text'" class="notice-text flex-1" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_news || null) != null) ? vss.config.frontend_config.style_news : ''">{{vss.config.content_text || ''}}</view>
                                                        <swiper
                                                            v-else
                                                            class="notice-swiper flex-1"
                                                            :style="layout_notice_swiper_style(vss.config)"
                                                            circular
                                                            :indicator-dots="false"
                                                            :autoplay="true"
                                                            :duration="400"
                                                            :interval="(parseInt(vss.config.interval || 3) || 3) * 1000"
                                                            :vertical="(vss.config.direction || 'vertical') != 'horizontal'"
                                                            :key="vss.config.direction"
                                                        >
                                                            <swiper-item v-for="(nt, nt_index) in (vss.config.data_list || [])" :key="nt_index">
                                                                <view class="notice-item ht-auto flex-row align-c" :style="layout_notice_list_style(vss.config)" @tap="layout_url_event" :data-value="nt.url || ''">
                                                                    <view class="text-line-1" style="line-height:1.4;">{{nt.title || ''}}</view>
                                                                </view>
                                                            </swiper-item>
                                                        </swiper>
                                                        <view v-if="(vss.config.more || null) != null" class="notice-more" :style="((vss.config.frontend_config || null) != null && (vss.config.frontend_config.style_more || null) != null) ? vss.config.frontend_config.style_more : ''" @tap="layout_url_event" :data-value="vss.config.more_url || ''">
                                                            {{vss.config.more}} >
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 导航 -->
                                                <block v-else-if="vss.value == 'nav'">
                                                    <view class="module-nav" :id="'layout-nav-' + layout_nav_key(index, indexchn, indexlay)" :class="'layout-nav-align-' + layout_nav_align(vss.config) + ' layout-nav-sub-align-' + layout_nav_sub_align(vss.config) + ' layout-nav-overflow-' + layout_nav_overflow(vss.config)" :style="layout_nav_vars(vss.config)" @mouseleave="layout_nav_hover_leave" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-sub-width="layout_nav_sub_width(vss.config)" :data-more-width="layout_nav_more_width(vss.config)" :data-align="layout_nav_align(vss.config)" :data-trigger="layout_nav_sub_trigger(vss.config)" :data-more-trigger="layout_nav_more_trigger(vss.config)" :data-overflow="layout_nav_overflow(vss.config)" :data-gap="layout_nav_gap(vss.config)">
                                                        <scroll-view v-if="layout_nav_overflow(vss.config) === 'scroll' || layout_nav_overflow(vss.config) === 'more'" scroll-x :show-scrollbar="false" class="module-nav-scroll" @scroll="layout_nav_scroll" :data-key="layout_nav_key(index, indexchn, indexlay)">
                                                            <view class="module-nav-list">
                                                                <view v-for="(nav, navi) in layout_nav_list(vss.config)" :key="navi" :id="'layout-nav-item-' + layout_nav_key(index, indexchn, indexlay) + '-' + navi" class="module-nav-item" :class="layout_nav_has_child(nav) ? 'has-children' : ''" @mouseenter="layout_nav_hover_enter" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-child="layout_nav_has_child(nav) ? 1 : 0" :data-trigger="layout_nav_sub_trigger(vss.config)" :data-more-trigger="layout_nav_more_trigger(vss.config)">
                                                                    <view class="module-nav-row" :style="layout_nav_item_style(vss.config)">
                                                                        <view class="module-nav-link" @tap="layout_nav_item_tap" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-value="layout_nav_has_child(nav) ? '' : (nav.url || '')" :data-child="layout_nav_has_child(nav) ? 1 : 0" :data-trigger="layout_nav_sub_trigger(vss.config)">{{nav.title || ''}}</view>
                                                                        <view v-if="layout_nav_has_child(nav)" class="module-nav-arrow" :class="layout_nav_is_open(index, indexchn, indexlay, navi) ? 'is-open' : ''" @tap.stop="layout_nav_toggle" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-trigger="layout_nav_sub_trigger(vss.config)">
                                                                            <iconfont :name="layout_nav_arrow_icon(vss.config)" size="24rpx"></iconfont>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </scroll-view>
                                                        <view v-else class="module-nav-list">
                                                            <view v-for="(nav, navi) in layout_nav_list(vss.config)" :key="navi" :id="'layout-nav-item-' + layout_nav_key(index, indexchn, indexlay) + '-' + navi" class="module-nav-item" :class="layout_nav_has_child(nav) ? 'has-children' : ''" @mouseenter="layout_nav_hover_enter" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-child="layout_nav_has_child(nav) ? 1 : 0" :data-trigger="layout_nav_sub_trigger(vss.config)" :data-more-trigger="layout_nav_more_trigger(vss.config)">
                                                                <view class="module-nav-row" :style="layout_nav_item_style(vss.config)">
                                                                    <view class="module-nav-link" @tap="layout_nav_item_tap" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-value="layout_nav_has_child(nav) ? '' : (nav.url || '')" :data-child="layout_nav_has_child(nav) ? 1 : 0" :data-trigger="layout_nav_sub_trigger(vss.config)">{{nav.title || ''}}</view>
                                                                    <view v-if="layout_nav_has_child(nav)" class="module-nav-arrow" :class="layout_nav_is_open(index, indexchn, indexlay, navi) ? 'is-open' : ''" @tap.stop="layout_nav_toggle" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-index="navi" :data-trigger="layout_nav_sub_trigger(vss.config)">
                                                                        <iconfont :name="layout_nav_arrow_icon(vss.config)" size="24rpx"></iconfont>
                                                                    </view>
                                                                </view>
                                                            </view>
                                                        </view>
                                                        <view v-if="layout_nav_overflow(vss.config) === 'more' && layout_nav_more_needed(layout_nav_key(index, indexchn, indexlay), vss.config)" :id="'layout-nav-more-' + layout_nav_key(index, indexchn, indexlay)" class="module-nav-item module-nav-more has-children" @tap.stop="layout_nav_more_toggle" @mouseenter="layout_nav_more_enter" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-trigger="layout_nav_more_trigger(vss.config)">
                                                            <view class="module-nav-row" :style="layout_nav_item_style(vss.config)">
                                                                <view class="module-nav-link">{{layout_nav_more_text(vss.config)}}</view>
                                                                <view class="module-nav-arrow">
                                                                    <iconfont :name="layout_nav_more_icon(vss.config)" size="24rpx"></iconfont>
                                                                </view>
                                                            </view>
                                                        </view>
                                                        <view v-if="layout_nav_more_is_open(layout_nav_key(index, indexchn, indexlay))" :id="'layout-nav-more-panel-' + layout_nav_key(index, indexchn, indexlay)" class="module-nav-more-panel" :style="layout_nav_more_box_style(vss.config, layout_nav_key(index, indexchn, indexlay))" @mouseenter="layout_nav_hover_keep" :data-key="layout_nav_key(index, indexchn, indexlay)" :data-trigger="layout_nav_more_trigger(vss.config)">
                                                            <view class="module-nav-more-gap"></view>
                                                            <view class="module-nav-more-arrow" :style="layout_nav_more_arrow_style(layout_nav_key(index, indexchn, indexlay))"></view>
                                                            <view v-for="(nav, navi) in layout_nav_more_list(vss.config, layout_nav_key(index, indexchn, indexlay))" :key="navi" class="module-nav-more-group">
                                                                <view v-if="layout_nav_has_child(nav)" class="module-nav-more-title">{{nav.title || ''}}</view>
                                                                <view v-else class="module-nav-more-link" @tap="layout_url_event" :data-value="nav.url || ''">{{nav.title || ''}}</view>
                                                                <view v-if="layout_nav_has_child(nav)" class="module-nav-more-sub">
                                                                    <view v-for="(navs, nsi) in nav.children" :key="nsi" class="module-nav-sub-link" @tap="layout_url_event" :data-value="navs.url || ''">{{navs.title || ''}}</view>
                                                                </view>
                                                            </view>
                                                        </view>
                                                        <view v-if="layout_nav_open_children(vss.config, index, indexchn, indexlay).length" :id="'layout-nav-sub-' + layout_nav_key(index, indexchn, indexlay)" class="module-nav-sub" :style="layout_nav_sub_box_style(vss.config, layout_nav_key(index, indexchn, indexlay))" @mouseenter="layout_nav_hover_keep" :data-trigger="layout_nav_sub_trigger(vss.config)">
                                                            <view class="module-nav-sub-arrow" :style="layout_nav_sub_arrow_style(layout_nav_key(index, indexchn, indexlay))"></view>
                                                            <view v-for="(navs, nsi) in layout_nav_open_children(vss.config, index, indexchn, indexlay)" :key="nsi" class="module-nav-sub-link" :style="layout_nav_child_style(vss.config)" @tap="layout_url_event" :data-value="navs.url || ''">{{navs.title || ''}}</view>
                                                        </view>
                                                    </view>
                                                </block>
                                                <!-- 富文本 -->
                                                <block v-else-if="vss.value == 'rich-text' && (vss.config.html || null) != null">
                                                    <mp-html :content="vss.config.html" />
                                                </block>
                                                <!-- HTML -->
                                                <block v-else-if="vss.value == 'html' && (vss.config.html || null) != null">
                                                    <mp-html :content="vss.config.html" />
                                                </block>
                                                <!-- 自定义画布：对齐 DIY 通用→内容(整区)→数据(每条)→画布 -->
                                                <block v-else-if="vss.value == 'custom'">
                                                    <view class="module-custom-ds-content" :style="layout_custom_ds_content_style(vss.config)">
                                                        <view class="layout-bg-image-layer" v-if="layout_custom_fc(vss.config).content_bg_image_style" :style="layout_custom_fc(vss.config).content_bg_image_style"></view>
                                                    <block v-if="layout_custom_is_scroll(vss.config)">
                                                        <view class="module-custom-ds-roll-wrap">
                                                        <swiper
                                                            class="module-custom-ds-roll"
                                                            :class="'is-' + (vss.config.data_source_direction || 'horizontal')"
                                                            :vertical="String(vss.config.data_source_direction || '') === 'vertical-scroll'"
                                                            :circular="true"
                                                            :autoplay="layout_custom_is_roll(vss.config)"
                                                            :interval="layout_custom_roll_interval(vss.config)"
                                                            :indicator-dots="false"
                                                            :display-multiple-items="layout_custom_roll_display(vss.config)"
                                                            :next-margin="layout_custom_roll_next_margin(vss.config)"
                                                            :style="layout_custom_roll_style(vss.config)"
                                                            @change="layout_custom_roll_change(index, indexchn, indexlay, vss.config, $event)">
                                                            <swiper-item
                                                                v-for="(slide, si) in layout_custom_roll_slides(vss.config)"
                                                                :key="si">
                                                                <view class="module-custom-ds-roll-page" :style="layout_custom_roll_page_style(vss.config)">
                                                                    <view
                                                                        v-for="(dsrow, dsri) in slide.items"
                                                                        :key="dsri"
                                                                        class="module-custom-ds-cell"
                                                                        :style="layout_custom_roll_cell_style(vss.config)">
                                                                    <view class="layout-bg-image-layer" v-if="layout_custom_fc(vss.config).item_bg_image_style" :style="layout_custom_fc(vss.config).item_bg_image_style"></view>
                                                                        <view class="module-custom-canvas" :style="layout_custom_canvas_style(layout_custom_active_config(vss.config))">
                                                                            <view class="module-custom-canvas-inner">
                                                                                <block v-for="(cel, cei) in layout_custom_active_list(vss.config)" :key="cei">
                                                                                    <view
                                                                                        v-if="cel && cel.is_enable != '0' && cel.is_enable !== 0 && layout_custom_el_condition_pass(cel, dsrow, vss.config)"
                                                                                        class="module-custom-el"
                                                                                        :class="layout_custom_el_class(cel)"
                                                                                        :style="layout_custom_el_style(cel, layout_custom_active_config(vss.config), cei)"
                                                                                        :data-value="layout_custom_el_url(cel, dsrow, vss.config)"
                                                                                        @tap="layout_url_event">
                                                                                        <view
                                                                                            v-if="cel.key == 'img' && layout_custom_el_img(cel, dsrow, vss.config)"
                                                                                            class="module-custom-el-img-wrap"
                                                                                            :style="layout_custom_el_img_wrap_style(cel, layout_custom_active_config(vss.config))">
                                                                                            <image
                                                                                                :src="layout_custom_el_img(cel, dsrow, vss.config)"
                                                                                                mode="aspectFill"
                                                                                                class="module-custom-el-img"
                                                                                                :style="layout_custom_el_img_radius_style(cel, layout_custom_active_config(vss.config))"></image>
                                                                                        </view>
                                                                                        <view
                                                                                            v-else-if="cel.key == 'line'"
                                                                                            class="module-custom-el-line"
                                                                                            :style="layout_custom_el_line_style(cel, layout_custom_active_config(vss.config))"></view>
                                                                                        <view
                                                                                            v-else-if="cel.key == 'icon'"
                                                                                            class="module-custom-el-icon"
                                                                                            :style="layout_custom_el_icon_wrap_style(cel, layout_custom_active_config(vss.config))">
                                                                                            <iconfont :name="'icon-' + layout_custom_el_icon_name(cel)" :size="layout_custom_el_icon_size(cel, layout_custom_active_config(vss.config))" :color="layout_custom_el_icon_color(cel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                        </view>
                                                                                        <view
                                                                                            v-else-if="cel.key == 'panel'"
                                                                                            class="module-custom-el-panel"
                                                                                            :style="layout_custom_el_panel_style(cel, layout_custom_active_config(vss.config))"></view>
                                                                                        <view
                                                                                            v-else-if="cel.key == 'group'"
                                                                                            class="module-custom-el-group-inner"
                                                                                            :class="layout_custom_group_is_h_scroll(cel) ? 'is-h-scroll' : ''"
                                                                                            :style="layout_custom_group_inner_style(cel)">
                                                                                            <view
                                                                                                v-if="layout_custom_group_is_scroll_dir(cel)"
                                                                                                class="module-custom-el-group-content module-custom-ds-roll-wrap"
                                                                                                :style="layout_custom_group_content_style(cel)">
                                                                                                <swiper
                                                                                                    class="module-custom-ds-roll"
                                                                                                    :class="'is-' + layout_custom_group_dir(cel)"
                                                                                                    :vertical="layout_custom_group_dir(cel) === 'vertical-scroll'"
                                                                                                    :circular="true"
                                                                                                    :autoplay="layout_custom_group_is_roll(cel)"
                                                                                                    :interval="layout_custom_group_roll_interval(cel)"
                                                                                                    :indicator-dots="false"
                                                                                                    :display-multiple-items="layout_custom_group_roll_display(cel)"
                                                                                                    :style="layout_custom_group_roll_style(cel, vss.config)"
                                                                                                    @change="layout_custom_group_roll_change(index, indexchn, indexlay, cel, dsri, $event)">
                                                                                                    <swiper-item
                                                                                                        v-for="(gslide, gsi) in layout_custom_group_roll_slides(cel, dsrow, vss.config)"
                                                                                                        :key="gsi">
                                                                                                        <view class="module-custom-ds-roll-page" :style="layout_custom_group_roll_page_style(cel)">
                                                                                                            <view
                                                                                                                v-for="(grow, gri) in gslide.items"
                                                                                                                :key="gri"
                                                                                                                class="module-custom-ds-cell"
                                                                                                                :style="layout_custom_group_page_cell_style(cel, vss.config, gri)">
                                                                                                            <view class="module-custom-el-group-item" :style="layout_custom_group_item_style(cel)">
                                                                                                                <block v-for="(gcel, gcei) in layout_custom_group_list(cel)" :key="gcei">
                                                                                                                    <view
                                                                                                                        v-if="gcel && gcel.is_enable != '0' && gcel.is_enable !== 0 && gcel.key != 'group' && layout_custom_el_condition_pass(gcel, grow, vss.config)"
                                                                                                                        class="module-custom-el"
                                                                                                                        :class="layout_custom_el_class(gcel)"
                                                                                                                        :style="layout_custom_group_child_style(gcel, cel, gcei)"
                                                                                                                        :data-value="layout_custom_el_url(gcel, grow, vss.config)"
                                                                                                                        @tap.stop="layout_url_event">
                                                                                                                        <view
                                                                                                                            v-if="gcel.key == 'img' && layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                            class="module-custom-el-img-wrap"
                                                                                                                            :style="layout_custom_el_img_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                            <image
                                                                                                                                :src="layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                                mode="aspectFill"
                                                                                                                                class="module-custom-el-img"
                                                                                                                                :style="layout_custom_el_img_radius_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></image>
                                                                                                                        </view>
                                                                                                                        <view
                                                                                                                            v-else-if="gcel.key == 'line'"
                                                                                                                            class="module-custom-el-line"
                                                                                                                            :style="layout_custom_el_line_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                        <view
                                                                                                                            v-else-if="gcel.key == 'icon'"
                                                                                                                            class="module-custom-el-icon"
                                                                                                                            :style="layout_custom_el_icon_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                            <iconfont :name="'icon-' + layout_custom_el_icon_name(gcel)" :size="layout_custom_el_icon_size(gcel, layout_custom_group_unit_config(cel, vss.config))" :color="layout_custom_el_icon_color(gcel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                                                        </view>
                                                                                                                        <view
                                                                                                                            v-else-if="gcel.key == 'panel'"
                                                                                                                            class="module-custom-el-panel"
                                                                                                                            :style="layout_custom_el_panel_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                        <view
                                                                                                                            v-else
                                                                                                                            class="module-custom-el-text"
                                                                                                                            :style="layout_custom_el_text_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                            <mp-html v-if="layout_custom_el_text_is_rich(gcel)" :content="layout_custom_el_text(gcel, grow, vss.config)" />
                                                                                                                            <block v-else>{{ layout_custom_el_text(gcel, grow, vss.config) }}</block>
                                                                                                                        </view>
                                                                                                                    </view>
                                                                                                                </block>
                                                                                                            </view>
                                                                                                            </view>
                                                                                                        </view>
                                                                                                    </swiper-item>
                                                                                                </swiper>
                                                                                                <view
                                                                                                    v-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)) && layout_custom_group_nav_style(cel) === 'number'"
                                                                                                    class="module-custom-ds-indicator is-number"
                                                                                                    :class="'is-pos-' + layout_custom_group_nav_pos(cel)"
                                                                                                    :style="layout_custom_group_nav_box_style(cel)">
                                                                                                    <text class="num-line">
                                                                                                        <text class="cur">{{ layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) + 1 }}</text>
                                                                                                        <text class="sep">/</text>
                                                                                                        <text class="total">{{ layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)).length }}</text>
                                                                                                    </text>
                                                                                                </view>
                                                                                                <view
                                                                                                    v-else-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)) && layout_custom_group_nav_style(cel) === 'progress'"
                                                                                                    class="module-custom-ds-indicator is-progress"
                                                                                                    :class="'is-pos-' + layout_custom_group_nav_pos(cel) + (layout_custom_group_nav_side(cel) ? ' is-side' : '')"
                                                                                                    :style="layout_custom_group_progress_style(cel)">
                                                                                                    <view
                                                                                                        v-for="pi in layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                                        :key="pi"
                                                                                                        class="seg"
                                                                                                        :class="pi < layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) ? 'is-done' : (pi === layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) ? 'is-on' : '')">
                                                                                                        <view class="fill" :class="pi === layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) && layout_custom_group_is_roll(cel) ? 'is-run' : ''"></view>
                                                                                                    </view>
                                                                                                </view>
                                                                                                <view
                                                                                                    v-else-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                                    class="module-custom-ds-indicator"
                                                                                                    :class="'is-' + layout_custom_group_nav_style(cel) + ' is-pos-' + layout_custom_group_nav_pos(cel) + (layout_custom_group_nav_side(cel) ? ' is-side' : '')"
                                                                                                    :style="layout_custom_group_nav_box_style(cel)">
                                                                                                    <view
                                                                                                        v-for="pi in layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                                        :key="pi"
                                                                                                        class="module-custom-ds-indicator-dot"
                                                                                                        :class="layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) === pi ? 'is-active' : ''"
                                                                                                        :style="layout_banner_dot_style(layout_custom_group_roll_config(cel), layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) === pi)"></view>
                                                                                                </view>
                                                                                            </view>
                                                                                            <view
                                                                                                v-else
                                                                                                class="module-custom-el-group-content"
                                                                                                :style="layout_custom_group_content_style(cel)">
                                                                                                <view class="module-custom-el-group-grid" :style="layout_custom_group_grid_style(cel)">
                                                                                                    <view
                                                                                                        v-for="(grow, gri) in layout_custom_group_render_rows(cel, dsrow, vss.config)"
                                                                                                        :key="gri"
                                                                                                        class="module-custom-el-group-cell"
                                                                                                        :style="layout_custom_group_cell_style(cel, vss.config, gri)">
                                                                                                        <view class="module-custom-el-group-item" :style="layout_custom_group_item_style(cel)">
                                                                                                            <block v-for="(gcel, gcei) in layout_custom_group_list(cel)" :key="gcei">
                                                                                                                <view
                                                                                                                    v-if="gcel && gcel.is_enable != '0' && gcel.is_enable !== 0 && gcel.key != 'group' && layout_custom_el_condition_pass(gcel, grow, vss.config)"
                                                                                                                    class="module-custom-el"
                                                                                                                    :class="layout_custom_el_class(gcel)"
                                                                                                                    :style="layout_custom_group_child_style(gcel, cel, gcei)"
                                                                                                                    :data-value="layout_custom_el_url(gcel, grow, vss.config)"
                                                                                                                    @tap.stop="layout_url_event">
                                                                                                                    <view
                                                                                                                        v-if="gcel.key == 'img' && layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                        class="module-custom-el-img-wrap"
                                                                                                                        :style="layout_custom_el_img_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                        <image
                                                                                                                            :src="layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                            mode="aspectFill"
                                                                                                                            class="module-custom-el-img"
                                                                                                                            :style="layout_custom_el_img_radius_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></image>
                                                                                                                    </view>
                                                                                                                    <view
                                                                                                                        v-else-if="gcel.key == 'line'"
                                                                                                                        class="module-custom-el-line"
                                                                                                                        :style="layout_custom_el_line_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                    <view
                                                                                                                        v-else-if="gcel.key == 'icon'"
                                                                                                                        class="module-custom-el-icon"
                                                                                                                        :style="layout_custom_el_icon_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                        <iconfont :name="'icon-' + layout_custom_el_icon_name(gcel)" :size="layout_custom_el_icon_size(gcel, layout_custom_group_unit_config(cel, vss.config))" :color="layout_custom_el_icon_color(gcel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                                                    </view>
                                                                                                                    <view
                                                                                                                        v-else-if="gcel.key == 'panel'"
                                                                                                                        class="module-custom-el-panel"
                                                                                                                        :style="layout_custom_el_panel_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                    <view
                                                                                                                        v-else
                                                                                                                        class="module-custom-el-text"
                                                                                                                        :style="layout_custom_el_text_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                        <mp-html v-if="layout_custom_el_text_is_rich(gcel)" :content="layout_custom_el_text(gcel, grow, vss.config)" />
                                                                                                                        <block v-else>{{ layout_custom_el_text(gcel, grow, vss.config) }}</block>
                                                                                                                    </view>
                                                                                                                </view>
                                                                                                            </block>
                                                                                                        </view>
                                                                                                    </view>
                                                                                                </view>
                                                                                            </view>
                                                                                        </view>
                                                                                        <view
                                                                                            v-else
                                                                                            class="module-custom-el-text"
                                                                                            :style="layout_custom_el_text_style(cel, layout_custom_active_config(vss.config))">
                                                                                            <mp-html v-if="layout_custom_el_text_is_rich(cel)" :content="layout_custom_el_text(cel, dsrow, vss.config)" />
                                                                                            <block v-else>{{ layout_custom_el_text(cel, dsrow, vss.config) }}</block>
                                                                                        </view>
                                                                                    </view>
                                                                                </block>
                                                                            </view>
                                                                        </view>
                                                                    </view>
                                                                </view>
                                                            </swiper-item>
                                                        </swiper>
                                                        <view
                                                            v-if="layout_custom_indicator_show(vss.config) && layout_custom_nav_style(vss.config) === 'number'"
                                                            class="module-custom-ds-indicator is-number"
                                                            :class="'is-pos-' + layout_custom_nav_pos(vss.config)"
                                                            :style="layout_custom_nav_box_style(vss.config) + layout_banner_fraction_style(vss.config)">
                                                            <text class="num-line">
                                                                <text class="cur" :style="layout_banner_fraction_cur_style(vss.config)">{{ layout_custom_roll_at(index, indexchn, indexlay) + 1 }}</text>
                                                                <text class="sep">/</text>
                                                                <text class="total">{{ layout_custom_roll_page_count(vss.config) }}</text>
                                                            </text>
                                                        </view>
                                                        <view
                                                            v-else-if="layout_custom_indicator_show(vss.config) && layout_custom_nav_style(vss.config) === 'progress'"
                                                            class="module-custom-ds-indicator is-progress"
                                                            :class="'is-pos-' + layout_custom_nav_pos(vss.config) + (layout_custom_nav_side(vss.config) ? ' is-side' : '')"
                                                            :style="layout_custom_progress_style(vss.config)">
                                                            <view
                                                                v-for="pi in layout_custom_roll_pages(vss.config)"
                                                                :key="pi"
                                                                class="seg"
                                                                :class="pi < layout_custom_roll_at(index, indexchn, indexlay) ? 'is-done' : (pi === layout_custom_roll_at(index, indexchn, indexlay) ? 'is-on' : '')">
                                                                <view class="fill" :class="pi === layout_custom_roll_at(index, indexchn, indexlay) && layout_custom_is_roll(vss.config) ? 'is-run' : ''"></view>
                                                            </view>
                                                        </view>
                                                        <view
                                                            v-else-if="layout_custom_indicator_show(vss.config)"
                                                            class="module-custom-ds-indicator"
                                                            :class="'is-' + layout_custom_nav_style(vss.config) + ' is-pos-' + layout_custom_nav_pos(vss.config) + (layout_custom_nav_side(vss.config) ? ' is-side' : '')"
                                                            :style="layout_custom_nav_box_style(vss.config)">
                                                            <view
                                                                v-for="pi in layout_custom_roll_pages(vss.config)"
                                                                :key="pi"
                                                                class="module-custom-ds-indicator-dot"
                                                                :class="layout_custom_roll_at(index, indexchn, indexlay) === pi ? 'is-active' : ''"
                                                                :style="layout_banner_dot_style(vss.config, layout_custom_roll_at(index, indexchn, indexlay) === pi)"></view>
                                                        </view>
                                                        </view>
                                                    </block>
                                                    <view v-else class="module-custom-ds-grid" :style="layout_custom_ds_grid_style(vss.config)">
                                                        <view
                                                            v-for="(dsrow, dsri) in layout_custom_ds_rows(vss.config)"
                                                            :key="dsri"
                                                            class="module-custom-ds-cell"
                                                            :style="layout_custom_ds_cell_style(vss.config)">
                                                            <view class="layout-bg-image-layer" v-if="layout_custom_fc(vss.config).item_bg_image_style" :style="layout_custom_fc(vss.config).item_bg_image_style"></view>
                                                                <view class="module-custom-canvas" :style="layout_custom_canvas_style(layout_custom_active_config(vss.config))">
                                                                    <view class="module-custom-canvas-inner">
                                                                        <block v-for="(cel, cei) in layout_custom_active_list(vss.config)" :key="cei">
                                                                            <view
                                                                                v-if="cel && cel.is_enable != '0' && cel.is_enable !== 0 && layout_custom_el_condition_pass(cel, dsrow, vss.config)"
                                                                                class="module-custom-el"
                                                                                :class="layout_custom_el_class(cel)"
                                                                                :style="layout_custom_el_style(cel, layout_custom_active_config(vss.config), cei)"
                                                                                :data-value="layout_custom_el_url(cel, dsrow, vss.config)"
                                                                                @tap="layout_url_event">
                                                                                <view
                                                                                    v-if="cel.key == 'img' && layout_custom_el_img(cel, dsrow, vss.config)"
                                                                                    class="module-custom-el-img-wrap"
                                                                                    :style="layout_custom_el_img_wrap_style(cel, layout_custom_active_config(vss.config))">
                                                                                    <image
                                                                                        :src="layout_custom_el_img(cel, dsrow, vss.config)"
                                                                                        mode="aspectFill"
                                                                                        class="module-custom-el-img"
                                                                                        :style="layout_custom_el_img_radius_style(cel, layout_custom_active_config(vss.config))"></image>
                                                                                </view>
                                                                                <view
                                                                                    v-else-if="cel.key == 'line'"
                                                                                    class="module-custom-el-line"
                                                                                    :style="layout_custom_el_line_style(cel, layout_custom_active_config(vss.config))"></view>
                                                                                <view
                                                                                    v-else-if="cel.key == 'icon'"
                                                                                    class="module-custom-el-icon"
                                                                                    :style="layout_custom_el_icon_wrap_style(cel, layout_custom_active_config(vss.config))">
                                                                                    <iconfont :name="'icon-' + layout_custom_el_icon_name(cel)" :size="layout_custom_el_icon_size(cel, layout_custom_active_config(vss.config))" :color="layout_custom_el_icon_color(cel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                </view>
                                                                                <view
                                                                                    v-else-if="cel.key == 'panel'"
                                                                                    class="module-custom-el-panel"
                                                                                    :style="layout_custom_el_panel_style(cel, layout_custom_active_config(vss.config))"></view>
                                                                                <view
                                                                                    v-else-if="cel.key == 'group'"
                                                                                    class="module-custom-el-group-inner"
                                                                                    :class="layout_custom_group_is_h_scroll(cel) ? 'is-h-scroll' : ''"
                                                                                    :style="layout_custom_group_inner_style(cel)">
                                                                                    <view
                                                                                        v-if="layout_custom_group_is_scroll_dir(cel)"
                                                                                        class="module-custom-el-group-content module-custom-ds-roll-wrap"
                                                                                        :style="layout_custom_group_content_style(cel)">
                                                                                        <swiper
                                                                                            class="module-custom-ds-roll"
                                                                                            :class="'is-' + layout_custom_group_dir(cel)"
                                                                                            :vertical="layout_custom_group_dir(cel) === 'vertical-scroll'"
                                                                                            :circular="true"
                                                                                            :autoplay="layout_custom_group_is_roll(cel)"
                                                                                            :interval="layout_custom_group_roll_interval(cel)"
                                                                                            :indicator-dots="false"
                                                                                            :display-multiple-items="layout_custom_group_roll_display(cel)"
                                                                                            :style="layout_custom_group_roll_style(cel, vss.config)"
                                                                                            @change="layout_custom_group_roll_change(index, indexchn, indexlay, cel, dsri, $event)">
                                                                                            <swiper-item
                                                                                                v-for="(gslide, gsi) in layout_custom_group_roll_slides(cel, dsrow, vss.config)"
                                                                                                :key="gsi">
                                                                                                <view class="module-custom-ds-roll-page" :style="layout_custom_group_roll_page_style(cel)">
                                                                                                    <view
                                                                                                        v-for="(grow, gri) in gslide.items"
                                                                                                        :key="gri"
                                                                                                        class="module-custom-ds-cell"
                                                                                                        :style="layout_custom_group_page_cell_style(cel, vss.config, gri)">
                                                                                                    <view class="module-custom-el-group-item" :style="layout_custom_group_item_style(cel)">
                                                                                                        <block v-for="(gcel, gcei) in layout_custom_group_list(cel)" :key="gcei">
                                                                                                            <view
                                                                                                                v-if="gcel && gcel.is_enable != '0' && gcel.is_enable !== 0 && gcel.key != 'group' && layout_custom_el_condition_pass(gcel, grow, vss.config)"
                                                                                                                class="module-custom-el"
                                                                                                                :class="layout_custom_el_class(gcel)"
                                                                                                                :style="layout_custom_group_child_style(gcel, cel, gcei)"
                                                                                                                :data-value="layout_custom_el_url(gcel, grow, vss.config)"
                                                                                                                @tap.stop="layout_url_event">
                                                                                                                <view
                                                                                                                    v-if="gcel.key == 'img' && layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                    class="module-custom-el-img-wrap"
                                                                                                                    :style="layout_custom_el_img_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                    <image
                                                                                                                        :src="layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                        mode="aspectFill"
                                                                                                                        class="module-custom-el-img"
                                                                                                                        :style="layout_custom_el_img_radius_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></image>
                                                                                                                </view>
                                                                                                                <view
                                                                                                                    v-else-if="gcel.key == 'line'"
                                                                                                                    class="module-custom-el-line"
                                                                                                                    :style="layout_custom_el_line_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                <view
                                                                                                                    v-else-if="gcel.key == 'icon'"
                                                                                                                    class="module-custom-el-icon"
                                                                                                                    :style="layout_custom_el_icon_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                    <iconfont :name="'icon-' + layout_custom_el_icon_name(gcel)" :size="layout_custom_el_icon_size(gcel, layout_custom_group_unit_config(cel, vss.config))" :color="layout_custom_el_icon_color(gcel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                                                </view>
                                                                                                                <view
                                                                                                                    v-else-if="gcel.key == 'panel'"
                                                                                                                    class="module-custom-el-panel"
                                                                                                                    :style="layout_custom_el_panel_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                                <view
                                                                                                                    v-else
                                                                                                                    class="module-custom-el-text"
                                                                                                                    :style="layout_custom_el_text_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                    <mp-html v-if="layout_custom_el_text_is_rich(gcel)" :content="layout_custom_el_text(gcel, grow, vss.config)" />
                                                                                                                    <block v-else>{{ layout_custom_el_text(gcel, grow, vss.config) }}</block>
                                                                                                                </view>
                                                                                                            </view>
                                                                                                        </block>
                                                                                                    </view>
                                                                                                    </view>
                                                                                                </view>
                                                                                            </swiper-item>
                                                                                        </swiper>
                                                                                        <view
                                                                                            v-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)) && layout_custom_group_nav_style(cel) === 'number'"
                                                                                            class="module-custom-ds-indicator is-number"
                                                                                            :class="'is-pos-' + layout_custom_group_nav_pos(cel)"
                                                                                            :style="layout_custom_group_nav_box_style(cel)">
                                                                                            <text class="num-line">
                                                                                                <text class="cur">{{ layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) + 1 }}</text>
                                                                                                <text class="sep">/</text>
                                                                                                <text class="total">{{ layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)).length }}</text>
                                                                                            </text>
                                                                                        </view>
                                                                                        <view
                                                                                            v-else-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config)) && layout_custom_group_nav_style(cel) === 'progress'"
                                                                                            class="module-custom-ds-indicator is-progress"
                                                                                            :class="'is-pos-' + layout_custom_group_nav_pos(cel) + (layout_custom_group_nav_side(cel) ? ' is-side' : '')"
                                                                                            :style="layout_custom_group_progress_style(cel)">
                                                                                            <view
                                                                                                v-for="pi in layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                                :key="pi"
                                                                                                class="seg"
                                                                                                :class="pi < layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) ? 'is-done' : (pi === layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) ? 'is-on' : '')">
                                                                                                <view class="fill" :class="pi === layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) && layout_custom_group_is_roll(cel) ? 'is-run' : ''"></view>
                                                                                            </view>
                                                                                        </view>
                                                                                        <view
                                                                                            v-else-if="layout_custom_group_indicator_show(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                            class="module-custom-ds-indicator"
                                                                                            :class="'is-' + layout_custom_group_nav_style(cel) + ' is-pos-' + layout_custom_group_nav_pos(cel) + (layout_custom_group_nav_side(cel) ? ' is-side' : '')"
                                                                                            :style="layout_custom_group_nav_box_style(cel)">
                                                                                            <view
                                                                                                v-for="pi in layout_custom_group_indicator_pages(cel, layout_custom_group_render_rows(cel, dsrow, vss.config))"
                                                                                                :key="pi"
                                                                                                class="module-custom-ds-indicator-dot"
                                                                                                :class="layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) === pi ? 'is-active' : ''"
                                                                                                :style="layout_banner_dot_style(layout_custom_group_roll_config(cel), layout_custom_group_roll_at(index, indexchn, indexlay, cel, dsri) === pi)"></view>
                                                                                        </view>
                                                                                    </view>
                                                                                    <view
                                                                                        v-else
                                                                                        class="module-custom-el-group-content"
                                                                                        :style="layout_custom_group_content_style(cel)">
                                                                                        <view class="module-custom-el-group-grid" :style="layout_custom_group_grid_style(cel)">
                                                                                            <view
                                                                                                v-for="(grow, gri) in layout_custom_group_render_rows(cel, dsrow, vss.config)"
                                                                                                :key="gri"
                                                                                                class="module-custom-el-group-cell"
                                                                                                :style="layout_custom_group_cell_style(cel, vss.config, gri)">
                                                                                                <view class="module-custom-el-group-item" :style="layout_custom_group_item_style(cel)">
                                                                                                    <block v-for="(gcel, gcei) in layout_custom_group_list(cel)" :key="gcei">
                                                                                                        <view
                                                                                                            v-if="gcel && gcel.is_enable != '0' && gcel.is_enable !== 0 && gcel.key != 'group' && layout_custom_el_condition_pass(gcel, grow, vss.config)"
                                                                                                            class="module-custom-el"
                                                                                                            :class="layout_custom_el_class(gcel)"
                                                                                                            :style="layout_custom_group_child_style(gcel, cel, gcei)"
                                                                                                            :data-value="layout_custom_el_url(gcel, grow, vss.config)"
                                                                                                            @tap.stop="layout_url_event">
                                                                                                            <view
                                                                                                                v-if="gcel.key == 'img' && layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                class="module-custom-el-img-wrap"
                                                                                                                :style="layout_custom_el_img_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                <image
                                                                                                                    :src="layout_custom_el_img(gcel, grow, vss.config)"
                                                                                                                    mode="aspectFill"
                                                                                                                    class="module-custom-el-img"
                                                                                                                    :style="layout_custom_el_img_radius_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></image>
                                                                                                            </view>
                                                                                                            <view
                                                                                                                v-else-if="gcel.key == 'line'"
                                                                                                                class="module-custom-el-line"
                                                                                                                :style="layout_custom_el_line_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                            <view
                                                                                                                v-else-if="gcel.key == 'icon'"
                                                                                                                class="module-custom-el-icon"
                                                                                                                :style="layout_custom_el_icon_wrap_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                <iconfont :name="'icon-' + layout_custom_el_icon_name(gcel)" :size="layout_custom_el_icon_size(gcel, layout_custom_group_unit_config(cel, vss.config))" :color="layout_custom_el_icon_color(gcel)" propContainerDisplay="inline-flex"></iconfont>
                                                                                                            </view>
                                                                                                            <view
                                                                                                                v-else-if="gcel.key == 'panel'"
                                                                                                                class="module-custom-el-panel"
                                                                                                                :style="layout_custom_el_panel_style(gcel, layout_custom_group_unit_config(cel, vss.config))"></view>
                                                                                                            <view
                                                                                                                v-else
                                                                                                                class="module-custom-el-text"
                                                                                                                :style="layout_custom_el_text_style(gcel, layout_custom_group_unit_config(cel, vss.config))">
                                                                                                                <mp-html v-if="layout_custom_el_text_is_rich(gcel)" :content="layout_custom_el_text(gcel, grow, vss.config)" />
                                                                                                                <block v-else>{{ layout_custom_el_text(gcel, grow, vss.config) }}</block>
                                                                                                            </view>
                                                                                                        </view>
                                                                                                    </block>
                                                                                                </view>
                                                                                            </view>
                                                                                        </view>
                                                                                    </view>
                                                                                </view>
                                                                                <view
                                                                                    v-else
                                                                                    class="module-custom-el-text"
                                                                                    :style="layout_custom_el_text_style(cel, layout_custom_active_config(vss.config))">
                                                                                    <mp-html v-if="layout_custom_el_text_is_rich(cel)" :content="layout_custom_el_text(cel, dsrow, vss.config)" />
                                                                                    <block v-else>{{ layout_custom_el_text(cel, dsrow, vss.config) }}</block>
                                                                                </view>
                                                                            </view>
                                                                        </block>
                                                                    </view>
                                                                </view>
                                                        </view>
                                                    </view>
                                                    </view>
                                                </block>
                                            </view>
                                        </view>
                                    </view>
                                </block>
                            </view>
                        </block>
                    </view>
                </view>
            </block>
        </block>
        <component-popup :propShow="layout_keywords_show" propPosition="bottom" @onclose="layout_keywords_close">
            <view class="layout-keywords-popup">
                <view class="layout-keywords-popup-close" @tap="layout_keywords_close">
                    <iconfont name="icon-close-line" size="28rpx" color="#999"></iconfont>
                </view>
                <scroll-view scroll-y class="layout-keywords-popup-scroll">
                    <view v-for="(wd, wi) in layout_keywords_list" :key="wi" class="layout-keywords-popup-item" :style="layout_keywords_item_style(wd)" @tap="layout_keywords_go" :data-value="wd.url || ''">{{wd.keywords}}</view>
                </scroll-view>
            </view>
        </component-popup>
    </view>
</template>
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
                custom_roll_pos: {},
                layout_nav_open: {},
                layout_nav_sub_fit: {},
                layout_nav_sub_arrow: {},
                layout_nav_more_from: {},
                layout_nav_more_open: {},
                layout_nav_more_fit: {},
                layout_nav_more_arrow: {}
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
                    this.layout_nav_more_measure();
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
            this.layout_nav_more_measure();
            var self = this;
            this._banner_timer = setInterval(function () {
                self.layout_banner_tick();
            }, 500);
            // H5 改窗宽时重测画布，避免档位/高度仍按旧宽度
            // #ifdef H5
            this._layout_custom_on_resize = function () {
                self.layout_custom_measure_width();
                self.layout_nav_sub_fit_open();
                self.layout_nav_more_fit_open();
                self.layout_nav_more_measure();
            };
            if (typeof window !== 'undefined' && window.addEventListener) {
                window.addEventListener('resize', this._layout_custom_on_resize);
            }
            // 页面滚动时收起已打开的二级和更多
            this._layout_nav_on_page_scroll = function () {
                self.layout_nav_popup_close_all();
            };
            if (typeof window !== 'undefined' && window.addEventListener) {
                window.addEventListener('scroll', this._layout_nav_on_page_scroll);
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
            if (this._layout_nav_on_page_scroll && typeof window !== 'undefined' && window.removeEventListener) {
                window.removeEventListener('scroll', this._layout_nav_on_page_scroll);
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

            layout_nav_list(config) {
                var list = config && config.data_list;
                return (list && list.length) ? list : [];
            },
            layout_nav_has_child(nav) {
                return !!(nav && nav.children && nav.children.length);
            },
            layout_nav_key(index, indexchn, indexlay) {
                return index + '-' + indexchn + '-' + indexlay;
            },
            // 小程序不支持 :has()，导航所在层级加类，避免二级被外层裁切
            layout_tree_has_nav(node) {
                if (!node) {
                    return false;
                }
                if (node.value === 'nav') {
                    return true;
                }
                var children = node.children;
                if (!children || !children.length) {
                    return false;
                }
                for (var i = 0; i < children.length; i++) {
                    if (this.layout_tree_has_nav(children[i])) {
                        return true;
                    }
                }
                return false;
            },
            layout_nav_host_class(node) {
                return this.layout_tree_has_nav(node) ? ' layout-nav-host' : '';
            },
            // 这一行里只要有导航弹窗打开，就抬高整行，避免被下一行挡住
            layout_nav_row_popup_class(index) {
                return this.layout_nav_scope_popup_open(String(index) + '-') ? ' is-nav-popup-open' : '';
            },
            layout_nav_col_popup_class(index, indexchn) {
                return this.layout_nav_scope_popup_open(String(index) + '-' + String(indexchn) + '-') ? ' is-nav-popup-open' : '';
            },
            layout_nav_scope_popup_open(prefix) {
                var open = this.layout_nav_open || {};
                var more = this.layout_nav_more_open || {};
                for (var key in open) {
                    if (String(key).indexOf(prefix) === 0 && open[key] !== undefined && open[key] !== null && open[key] !== '') {
                        return true;
                    }
                }
                for (var more_key in more) {
                    if (String(more_key).indexOf(prefix) === 0 && more[more_key]) {
                        return true;
                    }
                }
                return false;
            },
            layout_nav_align(config) {
                var align = (((config || {}).frontend_config || {}).nav_align) || 'left';
                return (align === 'center' || align === 'right') ? align : 'left';
            },
            layout_nav_overflow(config) {
                var fc = ((config || {}).frontend_config) || {};
                var mode = fc.nav_overflow || (config || {}).style_nav_overflow || '';
                return (mode === 'wrap' || mode === 'scroll' || mode === 'more') ? mode : 'more';
            },
            layout_nav_more_text(config) {
                var fc = ((config || {}).frontend_config) || {};
                return fc.nav_more_text || (config || {}).content_nav_more_text || '更多';
            },
            layout_nav_more_icon(config) {
                var fc = ((config || {}).frontend_config) || {};
                var icon = fc.nav_more_icon || (config || {}).style_nav_more_icon || 'more-o';
                icon = String(icon).replace(/^icon-/, '').replace(/[^A-Za-z0-9_-]/g, '');
                return 'icon-' + (icon || 'more-o');
            },
            layout_nav_more_style(config) {
                var fc = ((config || {}).frontend_config) || {};
                return fc.style_nav_more || fc.style_nav_sub || '';
            },
            layout_nav_more_width(config) {
                var fc = ((config || {}).frontend_config) || {};
                var raw = fc.nav_more_width;
                if (raw === undefined || raw === null || raw === '') {
                    raw = (config || {}).style_nav_more_width;
                }
                var n = parseInt(raw, 10);
                return (!isNaN(n) && n > 0) ? Math.min(1000, n) : 0;
            },
            // 更多宽度先按配置写上，避免测量完成前先铺满再收回
            layout_nav_more_box_style(config, key) {
                var style = this.layout_nav_more_style(config);
                var fit = ((this.layout_nav_more_fit || {})[key]) || '';
                if (fit) {
                    return style + fit;
                }
                var width = this.layout_nav_more_width(config);
                if (width > 0) {
                    style += 'width:' + width + 'px;max-width:100%;';
                    if (this.layout_nav_align(config) === 'right') {
                        style += 'left:auto;right:0;';
                    } else {
                        style += 'right:auto;';
                    }
                }
                return style;
            },
            layout_nav_more_fit_run(key) {
                var self = this;
                if (!key || !(this.layout_nav_more_open || {})[key]) {
                    var cleared = Object.assign({}, this.layout_nav_more_fit || {});
                    delete cleared[key];
                    this.layout_nav_more_fit = cleared;
                    this.layout_nav_more_arrow_place(key);
                    return;
                }
                this.$nextTick(function () {
                    var query = uni.createSelectorQuery().in(self);
                    query.select('#layout-nav-' + key).boundingClientRect();
                    query.select('#layout-nav-' + key).fields({ dataset: true });
                    query.select('#layout-nav-more-' + key).boundingClientRect();
                    query.exec(function (res) {
                        var nav = res && res[0];
                        var nav_data = res && res[1];
                        var more = res && res[2];
                        if (!nav || !more) {
                            self.layout_nav_more_arrow_place(key);
                            return;
                        }
                        var custom = parseInt((nav_data && nav_data.dataset && (nav_data.dataset.moreWidth || nav_data.dataset.morewidth)) || 0, 10) || 0;
                        if (custom > 1000) {
                            custom = 1000;
                        }
                        if (custom <= 0) {
                            var cleared = Object.assign({}, self.layout_nav_more_fit || {});
                            delete cleared[key];
                            self.layout_nav_more_fit = cleared;
                            self.layout_nav_more_arrow_place(key);
                            return;
                        }
                        var view_w = 0;
                        try {
                            view_w = uni.getSystemInfoSync().windowWidth || 0;
                        } catch (err) {}
                        if (!view_w && typeof window !== 'undefined') {
                            view_w = window.innerWidth || 0;
                        }
                        var bound_left = Math.max(nav.left, 0);
                        var bound_right = Math.min(nav.right, view_w || nav.right);
                        if (bound_right < bound_left) {
                            bound_left = 0;
                            bound_right = view_w || nav.width;
                        }
                        var bound_w = Math.max(0, bound_right - bound_left);
                        var width = Math.min(custom, bound_w || custom);
                        var align = '';
                        try {
                            align = (nav_data && nav_data.dataset && nav_data.dataset.align) || '';
                        } catch (err2) {}
                        var flip = String(align) === 'right';
                        var left_view = flip ? (more.right - width) : more.left;
                        if (left_view + width > bound_right) {
                            left_view = bound_right - width;
                        }
                        if (left_view < bound_left) {
                            left_view = bound_left;
                        }
                        var next = Object.assign({}, self.layout_nav_more_fit || {});
                        next[key] = 'width:' + width + 'px;left:' + (left_view - nav.left) + 'px;right:auto;max-width:' + bound_w + 'px;';
                        self.layout_nav_more_fit = next;
                        self.$nextTick(function () {
                            self.layout_nav_more_arrow_place(key);
                        });
                    });
                });
            },
            layout_nav_more_arrow_style(key) {
                var left = (this.layout_nav_more_arrow || {})[key];
                return left ? ('left:' + left + 'px;right:auto;') : '';
            },
            layout_nav_more_arrow_place(key) {
                var self = this;
                if (!key || !(this.layout_nav_more_open || {})[key]) {
                    var cleared = Object.assign({}, this.layout_nav_more_arrow || {});
                    delete cleared[key];
                    this.layout_nav_more_arrow = cleared;
                    return;
                }
                this.$nextTick(function () {
                    var query = uni.createSelectorQuery().in(self);
                    query.select('#layout-nav-more-' + key).boundingClientRect();
                    query.select('#layout-nav-more-panel-' + key).boundingClientRect();
                    query.exec(function (res) {
                        var more = res && res[0];
                        var panel = res && res[1];
                        if (!more || !panel || !panel.width) {
                            return;
                        }
                        var arrow = (more.left + more.width / 2) - panel.left - 6;
                        arrow = Math.max(6, Math.min(panel.width - 18, arrow));
                        var next = Object.assign({}, self.layout_nav_more_arrow || {});
                        next[key] = arrow;
                        self.layout_nav_more_arrow = next;
                    });
                });
            },
            layout_nav_gap(config) {
                var fc = ((config || {}).frontend_config) || {};
                var raw = fc.nav_gap;
                if (raw === undefined || raw === null || raw === '') {
                    raw = (config || {}).style_nav_gap;
                }
                var n = parseInt(raw, 10);
                return (!isNaN(n) && n > 0) ? n : 0;
            },
            layout_nav_sub_align(config) {
                var fc = ((config || {}).frontend_config) || {};
                var align = fc.nav_sub_align || (config || {}).style_nav_sub_align || 'left';
                return (align === 'center' || align === 'right') ? align : 'left';
            },
            layout_nav_sub_trigger(config) {
                return ((((config || {}).frontend_config || {}).nav_sub_trigger) === 'hover') ? 'hover' : 'click';
            },
            layout_nav_more_trigger(config) {
                var fc = ((config || {}).frontend_config) || {};
                var more = fc.nav_more_trigger || (config || {}).style_nav_more_trigger || '';
                if (more === 'hover' || more === 'click') {
                    return more;
                }
                return this.layout_nav_sub_trigger(config);
            },
            layout_nav_arrow_icon(config) {
                var fc = ((config || {}).frontend_config) || {};
                var icon = fc.nav_arrow_icon || (config || {}).style_nav_arrow_icon || 'angle-down';
                icon = String(icon).replace(/^icon-/, '').replace(/[^A-Za-z0-9_-]/g, '');
                return 'icon-' + (icon || 'angle-down');
            },
            layout_nav_hover_mode(trigger) {
                // #ifdef H5
                if (trigger !== 'hover' || typeof window === 'undefined' || !window.matchMedia) {
                    return false;
                }
                return window.matchMedia('(hover: hover) and (pointer: fine) and (min-width: 641px)').matches;
                // #endif
                return false;
            },
            layout_nav_vars(config) {
                return (((config || {}).frontend_config || {}).nav_vars) || '';
            },
            layout_nav_item_style(config) {
                return (((config || {}).frontend_config || {}).style_nav) || '';
            },
            layout_nav_child_style(config) {
                return (((config || {}).frontend_config || {}).style_nav_child) || '';
            },
            layout_nav_sub_style(config) {
                return (((config || {}).frontend_config || {}).style_nav_sub) || '';
            },
            layout_nav_sub_width(config) {
                var fc = ((config || {}).frontend_config) || {};
                var raw = fc.nav_sub_width;
                if (raw === undefined || raw === null || raw === '') {
                    raw = (config || {}).style_nav_sub_width;
                }
                var n = parseInt(raw, 10);
                return (!isNaN(n) && n > 0) ? Math.min(1000, n) : 0;
            },
            // 二级宽度先按配置写上，避免测量完成前先铺满再收回
            layout_nav_sub_box_style(config, key) {
                var style = this.layout_nav_sub_style(config);
                var fit = ((this.layout_nav_sub_fit || {})[key]) || '';
                if (fit) {
                    return style + fit;
                }
                var width = this.layout_nav_sub_width(config);
                if (width > 0) {
                    style += 'width:' + width + 'px;max-width:100%;';
                    if (this.layout_nav_align(config) === 'right') {
                        style += 'left:auto;right:0;';
                    } else {
                        style += 'right:auto;';
                    }
                }
                return style;
            },
            layout_nav_sub_arrow_style(key) {
                var left = (this.layout_nav_sub_arrow || {})[key];
                return left ? ('left:' + left + 'px;right:auto;') : '';
            },
            layout_nav_sub_fit_open() {
                var open = this.layout_nav_open || {};
                for (var key in open) {
                    if (Object.prototype.hasOwnProperty.call(open, key)) {
                        this.layout_nav_sub_fit_run(key);
                    }
                }
            },
            layout_nav_sub_fit_run(key) {
                var self = this;
                var navi = (this.layout_nav_open || {})[key];
                if (navi === undefined || navi === null || navi === '') {
                    var cleared = Object.assign({}, this.layout_nav_sub_fit || {});
                    var cleared_arrow = Object.assign({}, this.layout_nav_sub_arrow || {});
                    delete cleared[key];
                    delete cleared_arrow[key];
                    this.layout_nav_sub_fit = cleared;
                    this.layout_nav_sub_arrow = cleared_arrow;
                    return;
                }
                this.$nextTick(function () {
                    var query = uni.createSelectorQuery().in(self);
                    query.select('#layout-nav-' + key).boundingClientRect();
                    query.select('#layout-nav-' + key).fields({ dataset: true });
                    query.select('#layout-nav-item-' + key + '-' + navi).boundingClientRect();
                    query.exec(function (res) {
                        var nav = res && res[0];
                        var nav_data = res && res[1];
                        var item = res && res[2];
                        if (!nav || !item) {
                            return;
                        }
                        var custom = parseInt((nav_data && nav_data.dataset && (nav_data.dataset.subWidth || nav_data.dataset.subwidth)) || 0, 10) || 0;
                        if (custom <= 0) {
                            var cleared = Object.assign({}, self.layout_nav_sub_fit || {});
                            var cleared_arrow = Object.assign({}, self.layout_nav_sub_arrow || {});
                            delete cleared[key];
                            delete cleared_arrow[key];
                            self.layout_nav_sub_fit = cleared;
                            self.layout_nav_sub_arrow = cleared_arrow;
                            return;
                        }
                        var view_w = 0;
                        try {
                            view_w = uni.getSystemInfoSync().windowWidth || 0;
                        } catch (err) {}
                        if (!view_w && typeof window !== 'undefined') {
                            view_w = window.innerWidth || 0;
                        }
                        var bound_left = Math.max(nav.left, 0);
                        var bound_right = Math.min(nav.right, view_w || nav.right);
                        if (bound_right < bound_left) {
                            bound_left = 0;
                            bound_right = view_w || nav.width;
                        }
                        var bound_w = Math.max(0, bound_right - bound_left);
                        var width = Math.min(custom, bound_w || custom);
                        var align = '';
                        try {
                            align = (nav_data && nav_data.dataset && nav_data.dataset.align) || '';
                        } catch (err2) {}
                        var flip = String(align) === 'right';
                        var left_view = flip ? (item.right - width) : item.left;
                        if (left_view + width > bound_right) {
                            left_view = bound_right - width;
                        }
                        if (left_view < bound_left) {
                            left_view = bound_left;
                        }
                        var arrow = (item.left + item.width / 2) - left_view - 6;
                        arrow = Math.max(6, Math.min(width - 18, arrow));
                        var next = Object.assign({}, self.layout_nav_sub_fit || {});
                        var next_arrow = Object.assign({}, self.layout_nav_sub_arrow || {});
                        next[key] = 'width:' + width + 'px;left:' + (left_view - nav.left) + 'px;right:auto;max-width:' + bound_w + 'px;';
                        next_arrow[key] = arrow;
                        self.layout_nav_sub_fit = next;
                        self.layout_nav_sub_arrow = next_arrow;
                    });
                });
            },
            layout_nav_is_open(index, indexchn, indexlay, navi) {
                return String(this.layout_nav_open[this.layout_nav_key(index, indexchn, indexlay)]) === String(navi);
            },
            layout_nav_open_children(config, index, indexchn, indexlay) {
                var key = this.layout_nav_key(index, indexchn, indexlay);
                var navi = this.layout_nav_open[key];
                if (navi === undefined || navi === null || navi === '') {
                    return [];
                }
                var list = this.layout_nav_list(config);
                var item = list[navi] || {};
                return this.layout_nav_has_child(item) ? item.children : [];
            },
            layout_nav_toggle(e) {
                if (this.layout_nav_hover_mode(e.currentTarget.dataset.trigger || '')) {
                    return;
                }
                var key = e.currentTarget.dataset.key;
                var navi = e.currentTarget.dataset.index;
                var next = {};
                var current = this.layout_nav_open || {};
                for (var k in current) {
                    next[k] = current[k];
                }
                if (String(next[key]) === String(navi)) {
                    delete next[key];
                } else {
                    next[key] = navi;
                }
                this.layout_nav_open = next;
                this.layout_nav_more_close(key);
                this.layout_nav_sub_fit_run(key);
            },
            layout_nav_item_tap(e) {
                var child = String(e.currentTarget.dataset.child || '0') === '1';
                var url = e.currentTarget.dataset.value || '';
                if (!child || url) {
                    this.layout_url_event(e);
                    return;
                }
                this.layout_nav_toggle(e);
            },
            layout_nav_hover_enter(e) {
                if (!this.layout_nav_hover_mode(e.currentTarget.dataset.trigger || '')) {
                    return;
                }
                if (this._layout_nav_leave_timer) {
                    clearTimeout(this._layout_nav_leave_timer);
                    this._layout_nav_leave_timer = null;
                }
                var key = e.currentTarget.dataset.key;
                var child = String(e.currentTarget.dataset.child || '0') === '1';
                var next = {};
                var current = this.layout_nav_open || {};
                for (var k in current) {
                    if (k !== key) {
                        next[k] = current[k];
                    }
                }
                if (child) {
                    next[key] = e.currentTarget.dataset.index;
                } else {
                    delete next[key];
                }
                this.layout_nav_open = next;
                var more_trigger = e.currentTarget.dataset.moreTrigger || e.currentTarget.dataset.moretrigger || '';
                if (this.layout_nav_hover_mode(more_trigger)) {
                    this.layout_nav_more_close(key);
                }
                this.layout_nav_sub_fit_run(key);
            },
            layout_nav_hover_keep(e) {
                if (!this.layout_nav_hover_mode(e.currentTarget.dataset.trigger || '')) {
                    return;
                }
                if (this._layout_nav_leave_timer) {
                    clearTimeout(this._layout_nav_leave_timer);
                    this._layout_nav_leave_timer = null;
                }
            },
            // 导航总宽度超出容器时，右侧显示更多
            layout_nav_more_needed(key, config) {
                var from = (this.layout_nav_more_from || {})[key];
                if (from === undefined || from === null || from === '') {
                    return false;
                }
                return parseInt(from, 10) < this.layout_nav_list(config).length;
            },
            layout_nav_more_is_open(key) {
                return !!(this.layout_nav_more_open || {})[key];
            },
            // 更多弹窗列出全部导航，方便不滑动时直接点选
            layout_nav_more_list(config, key) {
                if (!this.layout_nav_more_needed(key, config)) {
                    return [];
                }
                return this.layout_nav_list(config);
            },
            // 当前导航展开了二级或更多时，抬高层级，避免被后面的导航挡住
            layout_nav_popup_class(module, index, indexchn, indexlay) {
                if (!module || module.value != 'nav') {
                    return '';
                }
                var key = this.layout_nav_key(index, indexchn, indexlay);
                var open = this.layout_nav_open || {};
                if (open[key] !== undefined && open[key] !== null && open[key] !== '') {
                    return ' is-nav-popup-open';
                }
                return this.layout_nav_more_is_open(key) ? ' is-nav-popup-open' : '';
            },
            // 页面滚动时收起全部已展开的二级和更多
            layout_nav_popup_close_all() {
                var open = this.layout_nav_open || {};
                var more = this.layout_nav_more_open || {};
                var has_open = false;
                var key;
                for (key in open) {
                    if (open[key] !== undefined && open[key] !== null && open[key] !== '') {
                        has_open = true;
                        break;
                    }
                }
                if (!has_open) {
                    for (key in more) {
                        if (more[key]) {
                            has_open = true;
                            break;
                        }
                    }
                }
                if (!has_open) {
                    return;
                }
                if (this._layout_nav_leave_timer) {
                    clearTimeout(this._layout_nav_leave_timer);
                    this._layout_nav_leave_timer = null;
                }
                this.layout_nav_open = {};
                this.layout_nav_more_open = {};
                this.layout_nav_sub_fit = {};
                this.layout_nav_sub_arrow = {};
                this.layout_nav_more_fit = {};
                this.layout_nav_more_arrow = {};
            },
            // 横向滑动时收起已展开的二级和更多
            layout_nav_scroll(e) {
                var key = e.currentTarget.dataset.key;
                if (!key) {
                    return;
                }
                var open = this.layout_nav_open || {};
                if (open[key] !== undefined && open[key] !== null && open[key] !== '') {
                    var next = {};
                    for (var k in open) {
                        if (k !== key) {
                            next[k] = open[k];
                        }
                    }
                    this.layout_nav_open = next;
                }
                if (this.layout_nav_more_is_open(key)) {
                    this.layout_nav_more_close(key);
                }
            },
            layout_nav_more_close(key) {
                var next = {};
                var current = this.layout_nav_more_open || {};
                for (var k in current) {
                    if (k !== key) {
                        next[k] = current[k];
                    }
                }
                this.layout_nav_more_open = next;
                var cleared = Object.assign({}, this.layout_nav_more_fit || {});
                var cleared_arrow = Object.assign({}, this.layout_nav_more_arrow || {});
                delete cleared[key];
                delete cleared_arrow[key];
                this.layout_nav_more_fit = cleared;
                this.layout_nav_more_arrow = cleared_arrow;
            },
            layout_nav_more_toggle(e) {
                var key = e.currentTarget.dataset.key;
                if (this.layout_nav_hover_mode(e.currentTarget.dataset.trigger || '')) {
                    return;
                }
                var next = {};
                var current = this.layout_nav_more_open || {};
                for (var k in current) {
                    if (k !== key) {
                        next[k] = current[k];
                    }
                }
                if (!current[key]) {
                    next[key] = 1;
                }
                this.layout_nav_more_open = next;
                var open = {};
                var opened = this.layout_nav_open || {};
                for (var ok in opened) {
                    if (ok !== key) {
                        open[ok] = opened[ok];
                    }
                }
                this.layout_nav_open = open;
                this.layout_nav_more_fit_run(key);
            },
            layout_nav_more_enter(e) {
                if (!this.layout_nav_hover_mode(e.currentTarget.dataset.trigger || '')) {
                    return;
                }
                if (this._layout_nav_leave_timer) {
                    clearTimeout(this._layout_nav_leave_timer);
                    this._layout_nav_leave_timer = null;
                }
                var key = e.currentTarget.dataset.key;
                var next = {};
                next[key] = 1;
                this.layout_nav_more_open = next;
                this.layout_nav_more_fit_run(key);
            },
            layout_nav_more_fit_open() {
                var open = this.layout_nav_more_open || {};
                for (var key in open) {
                    if (Object.prototype.hasOwnProperty.call(open, key)) {
                        this.layout_nav_more_fit_run(key);
                    }
                }
            },
            layout_nav_more_nodes(config) {
                var nodes = [];
                var pages = this.propData || [];
                for (var i = 0; i < pages.length; i++) {
                    var cols = (pages[i] && pages[i].children) || [];
                    for (var c = 0; c < cols.length; c++) {
                        var mods = (cols[c] && cols[c].children) || [];
                        for (var m = 0; m < mods.length; m++) {
                            if (mods[m] && mods[m].value === 'nav') {
                                nodes.push({
                                    key: this.layout_nav_key(i, c, m),
                                    config: mods[m].config || {}
                                });
                            }
                        }
                    }
                }
                return nodes;
            },
            layout_nav_more_measure() {
                var self = this;
                if (this._layout_nav_more_timer) {
                    clearTimeout(this._layout_nav_more_timer);
                }
                this._layout_nav_more_timer = setTimeout(function () {
                    self._layout_nav_more_timer = null;
                    self.layout_nav_more_measure_run();
                }, 40);
            },
            // 量导航总宽度。超出容器就保留全部项并在右侧显示更多
            layout_nav_more_measure_run() {
                var self = this;
                var nodes = this.layout_nav_more_nodes();
                var has_more = false;
                for (var i = 0; i < nodes.length; i++) {
                    if (this.layout_nav_overflow(nodes[i].config) === 'more') {
                        has_more = true;
                    }
                }
                if (!has_more) {
                    this.layout_nav_more_from = {};
                    this.layout_nav_more_open = {};
                    return;
                }
                this.$nextTick(function () {
                    var query = uni.createSelectorQuery().in(self);
                    for (var n = 0; n < nodes.length; n++) {
                        if (self.layout_nav_overflow(nodes[n].config) !== 'more') {
                            continue;
                        }
                        query.select('#layout-nav-' + nodes[n].key).boundingClientRect();
                        query.select('#layout-nav-' + nodes[n].key).fields({ dataset: true });
                        var count = self.layout_nav_list(nodes[n].config).length;
                        for (var j = 0; j < count; j++) {
                            query.select('#layout-nav-item-' + nodes[n].key + '-' + j).boundingClientRect();
                        }
                    }
                    query.exec(function (res) {
                        var cursor = 0;
                        var next_from = {};
                        var keep_open = {};
                        for (var n = 0; n < nodes.length; n++) {
                            if (self.layout_nav_overflow(nodes[n].config) !== 'more') {
                                continue;
                            }
                            var nav = res && res[cursor];
                            var nav_data = res && res[cursor + 1];
                            cursor += 2;
                            var list = self.layout_nav_list(nodes[n].config);
                            var gap = 0;
                            try {
                                gap = parseInt((nav_data && nav_data.dataset && (nav_data.dataset.gap || 0)) || 0, 10) || 0;
                            } catch (err) {}
                            var avail = nav && nav.width ? nav.width : 0;
                            var total = 0;
                            for (var j = 0; j < list.length; j++) {
                                var item = res && res[cursor];
                                cursor += 1;
                                total += (item && item.width ? item.width : 0) + (j ? gap : 0);
                            }
                            if (!avail || total <= avail + 1) {
                                next_from[nodes[n].key] = list.length;
                            } else {
                                next_from[nodes[n].key] = 0;
                                if ((self.layout_nav_more_open || {})[nodes[n].key]) {
                                    keep_open[nodes[n].key] = 1;
                                }
                            }
                        }
                        self.layout_nav_more_from = next_from;
                        self.layout_nav_more_open = keep_open;
                    });
                });
            },
            layout_nav_hover_leave(e) {
                var ds = e.currentTarget.dataset || {};
                var sub_hover = this.layout_nav_hover_mode(ds.trigger || '');
                var more_hover = this.layout_nav_hover_mode(ds.moreTrigger || ds.moretrigger || '');
                if (!sub_hover && !more_hover) {
                    return;
                }
                var key = e.currentTarget.dataset.key;
                var self = this;
                if (this._layout_nav_leave_timer) {
                    clearTimeout(this._layout_nav_leave_timer);
                }
                this._layout_nav_leave_timer = setTimeout(function () {
                    if (sub_hover) {
                        var next = {};
                        var current = self.layout_nav_open || {};
                        for (var k in current) {
                            if (k !== key) {
                                next[k] = current[k];
                            }
                        }
                        self.layout_nav_open = next;
                        self.layout_nav_sub_fit_run(key);
                    }
                    if (more_hover) {
                        self.layout_nav_more_close(key);
                    }
                    self._layout_nav_leave_timer = null;
                }, 120);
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
<style>
    /**
     * 布局基础：外层色/渐变 + 绝对定位空图层（与 PC / DIY 一致）
     * border-box：内边距计入宽度
     * width:auto：外边距在块级下自动挤占宽度，避免 width:100% + margin 往右侧溢出
     */
    /* 列表壳：列布局，避免首尾行上下外边距塌到外层设计容器 */
    .layout-list{
        display:flex;
        flex-direction:column;
        width:100%;
        box-sizing:border-box;
        position:relative;
        z-index:0;
    }
    .layout-view,
    .layout-content-children,
    .layout-content-container,
    .layout-content,
    .module-content,
    .module-box{
        position:relative;
        z-index:0;
        box-sizing:border-box;
        max-width:100%;
    }
    .layout-view,
    .layout-content-children,
    .layout-content-container{
        display:block;
        width:auto;
        overflow:hidden;
    }
    /* 布局内容层保持居中；有 am-container 时用限宽，勿被 max-width:100% 盖掉 */
    .layout-view > .layout-content-children{
        width:100%;
        margin-left:auto;
        margin-right:auto;
        max-width:100%;
        box-sizing:border-box;
    }
    /* WXSS 不支持 :not()，限宽用独立的 limit 类正选 */
    .layout-view > .layout-content-children.layout-content-children-limit{
        max-width:1000px;
    }
    .layout-bg-image-layer{
        position:absolute;left:0;right:0;top:0;bottom:0;width:100%;height:100%;
        box-sizing:border-box;background-color:transparent;pointer-events:none;z-index:-1;
        border-radius:inherit;
    }
    
    /**
     * 模块类型样式 - 数据列表
     */
    /* 列表用 grid 分列；奇数屏宽下 1fr 仍可能落到 .5px，无间距时再用 gapless 重叠 1px 盖缝 */
    .module-list-content{display:grid;grid-template-columns:minmax(0,1fr);gap:0;align-items:start}
    .module-list-content .item{float:none;box-sizing:border-box;min-width:0;width:auto;max-width:none;margin:0;padding:0}
    /* width:auto：外边距挤占可用宽，避免 width:100% + margin 往右撑出 */
    .module-list-content .item > .module-item{width:auto;max-width:100%;box-sizing:border-box;display:block}
    /* 左图右文：flex 横排；勿依赖 float，否则图 width:100% 时文案会掉到下一行 */
    .module-list-content.is-leftright .item > .module-item{display:flex;align-items:flex-start;overflow:hidden}
    .module-list-content.is-leftright .module-item > .fl{float:none}
    .module-list-content.is-leftright .module-item > .fl:first-child{flex:0 0 auto;max-width:46%;overflow:hidden}
    .module-list-content.is-leftright .module-item > .item-info.fl,
    .module-list-content.is-leftright .module-item > .fl:last-child{flex:1 1 auto;min-width:0;width:auto !important;max-width:none}
    /* 无间距：容器铺默认卡片白底 + 卡片外扩 1px，双保险盖住半像素缝 */
    .module-list-gapless{overflow:hidden;background-color:#fff}
    .module-list-gapless .item > .module-item{width:calc(100% + 1px);margin-bottom:-1px;position:relative;z-index:1}
    .module-list-content-avg-1{width:calc(100% + 1px);margin-left:-1px;margin-top:-1px;}
    .module-list-content-avg-2{width:calc(100% + 2px);margin-left:-2px;margin-top:-2px;}
    .module-list-content-avg-3{width:calc(100% + 3px);margin-left:-3px;margin-top:-3px;}
    .module-list-content-avg-4{width:calc(100% + 4px);margin-left:-4px;margin-top:-4px;}
    .module-list-content-avg-5{width:calc(100% + 5px);margin-left:-5px;margin-top:-5px;}
    .module-list-content-avg-6{width:calc(100% + 6px);margin-left:-6px;margin-top:-6px;}
    .module-list-content-avg-7{width:calc(100% + 7px);margin-left:-7px;margin-top:-7px;}
    .module-list-content-avg-8{width:calc(100% + 8px);margin-left:-8px;margin-top:-8px;}
    .module-list-content-avg-9{width:calc(100% + 9px);margin-left:-9px;margin-top:-9px;}
    .module-list-content-avg-10{width:calc(100% + 10px);margin-left:-10px;margin-top:-10px;}
    .module-list-content-avg-11{width:calc(100% + 11px);margin-left:-11px;margin-top:-11px;}
    .module-list-content-avg-12{width:calc(100% + 12px);margin-left:-12px;margin-top:-12px;}
    .module-list-content-avg-13{width:calc(100% + 13px);margin-left:-13px;margin-top:-13px;}
    .module-list-content-avg-14{width:calc(100% + 14px);margin-left:-14px;margin-top:-14px;}
    .module-list-content-avg-15{width:calc(100% + 15px);margin-left:-15px;margin-top:-15px;}
    .module-list-content-avg-16{width:calc(100% + 16px);margin-left:-16px;margin-top:-16px;}
    .module-list-content-avg-17{width:calc(100% + 17px);margin-left:-17px;margin-top:-17px;}
    .module-list-content-avg-18{width:calc(100% + 18px);margin-left:-18px;margin-top:-18px;}
    .module-list-content-avg-19{width:calc(100% + 19px);margin-left:-19px;margin-top:-19px;}
    .module-list-content-avg-20{width:calc(100% + 20px);margin-left:-20px;margin-top:-20px;}
    .module-list-content-avg-21{width:calc(100% + 21px);margin-left:-21px;margin-top:-21px;}
    .module-list-content-avg-22{width:calc(100% + 22px);margin-left:-22px;margin-top:-22px;}
    .module-list-content-avg-23{width:calc(100% + 23px);margin-left:-23px;margin-top:-23px;}
    .module-list-content-avg-24{width:calc(100% + 24px);margin-left:-24px;margin-top:-24px;}
    .module-list-content-avg-25{width:calc(100% + 25px);margin-left:-25px;margin-top:-25px;}
    .module-list-content-avg-26{width:calc(100% + 26px);margin-left:-26px;margin-top:-26px;}
    .module-list-content-avg-27{width:calc(100% + 27px);margin-left:-27px;margin-top:-27px;}
    .module-list-content-avg-28{width:calc(100% + 28px);margin-left:-28px;margin-top:-28px;}
    .module-list-content-avg-29{width:calc(100% + 29px);margin-left:-29px;margin-top:-29px;}
    .module-list-content-avg-30{width:calc(100% + 30px);margin-left:-30px;margin-top:-30px;}
    .module-list-sm-1{grid-template-columns:minmax(0,1fr);}
    .module-list-sm-2{grid-template-columns:repeat(2,minmax(0,1fr));}
    .module-list-sm-3{grid-template-columns:repeat(3,minmax(0,1fr));}
    .module-list-sm-4{grid-template-columns:repeat(4,minmax(0,1fr));}
    .module-list-sm-5{grid-template-columns:repeat(5,minmax(0,1fr));}
    .module-list-sm-6{grid-template-columns:repeat(6,minmax(0,1fr));}
    .module-list-sm-7{grid-template-columns:repeat(7,minmax(0,1fr));}
    .module-list-sm-8{grid-template-columns:repeat(8,minmax(0,1fr));}
    .module-list-sm-9{grid-template-columns:repeat(9,minmax(0,1fr));}
    .module-list-sm-10{grid-template-columns:repeat(10,minmax(0,1fr));}
    .module-list-sm-11{grid-template-columns:repeat(11,minmax(0,1fr));}
    .module-list-sm-12{grid-template-columns:repeat(12,minmax(0,1fr));}
    
    /**
     * 商品列表
     */
    .module-goods-tabs-body{box-sizing:border-box}
    .module-goods-tabs-nav{width:100%;margin-bottom:8px;padding:var(--goods-tabs-bar-pad, 0);border-radius:var(--goods-tabs-bar-radius, 0);background:var(--goods-tabs-track-bg, transparent);white-space:nowrap}
    .module-goods-tabs-nav-row{display:inline-flex;align-items:center;gap:var(--goods-tabs-gap, 4px);min-width:100%;vertical-align:top}
    .module-goods-tabs-item{box-sizing:border-box;flex:0 0 auto;padding:var(--goods-tabs-item-pad, 4px 10px);color:var(--goods-tabs-color, #666);background:var(--goods-tabs-bg, transparent);font-size:var(--goods-tabs-font-size, 14px);line-height:1.4;white-space:nowrap;border-radius:var(--goods-tabs-radius, 0);border-width:var(--goods-tabs-border-width, 0);border-style:var(--goods-tabs-border-style, solid);border-color:var(--goods-tabs-border, transparent);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor, transparent)}
    .module-goods-tabs-line .module-goods-tabs-item.active{color:var(--goods-tabs-active, #e22c08);background:var(--goods-tabs-bg-active, transparent);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor-active, var(--goods-tabs-active, #e22c08))}
    .module-goods-tabs-button .module-goods-tabs-nav-row{gap:var(--goods-tabs-gap, 6px)}
    .module-goods-tabs-button .module-goods-tabs-item{border-radius:var(--goods-tabs-radius, 100px);background:var(--goods-tabs-bg, #f5f5f5)}
    .module-goods-tabs-button .module-goods-tabs-item.active{background:var(--goods-tabs-bg-active, #e22c08);color:var(--goods-tabs-active, #fff);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor-active, transparent)}
    .module-goods-tabs-card .module-goods-tabs-nav{position:relative}
    .module-goods-tabs-card .module-goods-tabs-nav-row{align-items:flex-end;gap:var(--goods-tabs-gap, 4px)}
    .module-goods-tabs-card .module-goods-tabs-nav::after{content:'';position:absolute;left:0;right:0;bottom:0;height:var(--goods-tabs-border-width, 1px);background:var(--goods-tabs-border, #eee);z-index:1;pointer-events:none}
    .module-goods-tabs-card .module-goods-tabs-item{position:relative;z-index:0;background:var(--goods-tabs-bg, #f7f7f7);border-width:var(--goods-tabs-border-width, 1px);border-style:var(--goods-tabs-border-style, solid);border-color:var(--goods-tabs-border, #eee);border-bottom-width:0;border-radius:var(--goods-tabs-radius, 4px 4px 0 0);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor, transparent)}
    .module-goods-tabs-card .module-goods-tabs-item.active{z-index:2;background:var(--goods-tabs-bg-active, #fff);color:var(--goods-tabs-active, #e22c08);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor-active, transparent)}
    .module-goods-tabs-segment .module-goods-tabs-nav{padding:var(--goods-tabs-bar-pad, 2px);background:var(--goods-tabs-track-bg, #f2f2f2);border-radius:var(--goods-tabs-bar-radius, 6px)}
    .module-goods-tabs-segment .module-goods-tabs-nav-row{gap:var(--goods-tabs-gap, 0)}
    .module-goods-tabs-segment .module-goods-tabs-item{flex:1;text-align:center;border-radius:0}
    .module-goods-tabs-segment .module-goods-tabs-item.active{background:var(--goods-tabs-bg-active, #fff);color:var(--goods-tabs-active, #e22c08);border-radius:var(--goods-tabs-radius, 4px);box-shadow:inset 0 -2px 0 var(--goods-tabs-decor-active, transparent)}
    .module-goods-content .module-item{position:relative;z-index:0;background-color:#fff}
    .module-item.is-info-float{overflow:visible}
    .module-item.is-info-float .item-info{position:relative;z-index:2}
    .module-goods-content .module-item .item-info{position:relative;z-index:0}
    .module-goods-content .module-item .module-title{margin-bottom:5px;max-width:100%;overflow:hidden;text-overflow:ellipsis;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;min-height:40px;height:40px;line-height:20px;font-size:12px;white-space:initial;word-break:break-word}
    .module-goods-content .module-item .module-title.module-title-line-1{-webkit-line-clamp:1;min-height:20px;height:20px}
    .module-goods-content .module-item .module-title.module-title-line-2{-webkit-line-clamp:2;min-height:40px;height:40px}
    .module-goods-content .module-item .module-title.module-title-custom-size{line-height:1.4;min-height:0;height:2.8em}
    .module-goods-content .module-item .module-title.module-title-custom-size.module-title-line-1{height:1.4em}
    .module-goods-content .module-item .module-title.module-title-custom-size.module-title-line-2{height:2.8em}
    .module-goods-content .module-item .module-price-box{width:100%;line-height:normal;overflow:visible;text-overflow:ellipsis;white-space:nowrap}
    .module-goods-content .module-item .module-price-box + .module-title{margin-top:5px;margin-bottom:0}
    .module-goods-content .module-item .module-price{word-wrap:normal;text-overflow:ellipsis;white-space:nowrap;font-size:14px;line-height:normal}
    .module-goods-content .module-item .module-price-original{color:#999;font-size:12px;font-weight:normal;line-height:normal}
    .module-goods-content .module-item .module-price-original .module-price-symbol,
    .module-goods-content .module-item .module-price-original .module-price-num{color:#999;text-decoration:line-through}
    .module-goods-content .module-item .module-price-symbol,
    .module-goods-content .module-item .module-price-num{line-height:1.4}

    /**
     * 文章列表
     */
    .module-article-content .module-item{position:relative;z-index:0;background-color:#fff}
    .module-article-content .module-item .item-info{position:relative;z-index:0}
    .module-item .item-info .images-text-btn-wrap{width:100%;box-sizing:border-box}
    .module-item .item-info .images-text-btn{display:inline-block;position:relative;box-sizing:border-box;max-width:100%;line-height:1.4}
    .module-item .item-info .images-text-btn .layout-bg-image-layer{z-index:0}
    .module-item .item-info .images-text-btn text{position:relative;z-index:1}
    .module-article-content .module-article-meta{min-width:0}
    .module-article-content .module-article-meta-with-info{display:flex;align-items:center;min-width:0}
    .module-article-content .module-article-title{margin:0;line-height:20px;font-size:14px;color:var(--text-color, #333);max-width:100%;overflow:hidden}
    .module-article-content .module-article-title.single-text{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
    .module-article-content .module-article-title.module-article-title-line-2{display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;white-space:initial;line-height:20px;height:40px;word-break:break-word}
    .module-article-content .module-article-title.module-article-title-custom-size{line-height:1.4;height:auto}
    .module-article-content .module-article-title.module-article-title-custom-size.module-article-title-line-2{height:2.8em;line-height:1.4}
    .module-article-content .module-article-meta-with-info .module-article-title{flex:1 1 auto;min-width:0;margin-right:8px}
    .module-article-content .module-article-meta-row{display:flex;align-items:center;white-space:nowrap;line-height:normal;font-size:12px;color:var(--text-weak-color, #999);min-width:0}
    .module-article-content .module-article-meta-with-info .module-article-meta-row{flex:0 1 auto;max-width:45%;justify-content:flex-end;margin-left:auto;overflow:hidden}
    .module-article-content .module-article-meta-info-alone .module-article-meta-row{justify-content:space-between;margin-top:2px;max-width:none}
    .module-article-content .module-article-meta-info-top{display:flex;flex-direction:column-reverse;align-items:stretch}
    .module-article-content .module-article-meta-info-top.module-article-meta-with-info .module-article-title{margin-right:0}
    .module-article-content .module-article-meta-info-top.module-article-meta-with-info .module-article-meta-row{margin-left:0;justify-content:space-between;width:100%;max-width:none;overflow:visible}
    .module-article-content .module-article-meta-info-top.module-article-meta-info-alone .module-article-meta-row{margin-top:0;margin-bottom:2px}
    .module-article-content .module-article-time{margin:0;min-width:0;line-height:1.4;overflow:hidden;text-overflow:ellipsis}
    .module-article-content .module-article-access{display:inline-flex;align-items:center;flex:0 0 auto;margin-left:8px;line-height:1.4}
    .module-article-content .module-article-meta-info-alone .module-article-access{margin-left:0}
    .module-article-content .module-article-access-num{margin-left:2px}

    /**
     * 布局边距、边线：手机只读小屏变量（缺省已在 JS 里用中屏补齐，避免嵌套 var 告警）
     */
    .layout-view,
    .layout-content-container,
    .layout-container .layout-content-container.am-container {
        margin-top: var(--l-sm-mt, 0px);
        margin-right: var(--l-sm-mr, 0px);
        margin-bottom: var(--l-sm-mb, 0px);
        margin-left: var(--l-sm-ml, 0px);
        padding-top: var(--l-sm-pt, 0px);
        padding-right: var(--l-sm-pr, 0px);
        padding-bottom: var(--l-sm-pb, 0px);
        padding-left: var(--l-sm-pl, 0px);
        border-top-width: var(--l-sm-bt, 0px);
        border-right-width: var(--l-sm-br, 0px);
        border-bottom-width: var(--l-sm-bb, 0px);
        border-left-width: var(--l-sm-bl, 0px);
        border-top-style: var(--l-sm-st, none);
        border-right-style: var(--l-sm-sr, none);
        border-bottom-style: var(--l-sm-sb, none);
        border-left-style: var(--l-sm-sl, none);
    }
     
    /**
     * 模块基础样式
     */
    .module-images-overlay-host{position:relative;display:block;overflow:hidden;width:100%;height:100%}
    .layout-banner-slide-host{width:100%;height:100%}
    /* 叠加层铺满图片左右可用宽度（扣边距），长文案横排换行；位置只分上/中/下，左右由各文案对齐控制 */
    .module-images-overlay{position:absolute;z-index:2;box-sizing:border-box;left:var(--overlay-inset, 10px);right:var(--overlay-inset, 10px);width:auto;max-width:none;pointer-events:none}
    .module-images-overlay .images-overlay-title,
    .module-images-overlay .images-overlay-desc{display:block;margin:0;word-break:break-word}
    .module-images-overlay .images-text-btn-wrap,
    .module-images-overlay .images-text-btn{pointer-events:auto}
    .layout-overlay-pos-top,
    .layout-overlay-pos-tl,
    .layout-overlay-pos-tc,
    .layout-overlay-pos-tr{top:var(--overlay-inset, 10px);bottom:auto;transform:none}
    .layout-overlay-pos-middle,
    .layout-overlay-pos-ml,
    .layout-overlay-pos-mr{top:50%;bottom:auto;transform:translateY(-50%)}
    .layout-overlay-pos-bottom,
    .layout-overlay-pos-bl,
    .layout-overlay-pos-bc,
    .layout-overlay-pos-br{bottom:var(--overlay-inset, 10px);top:auto;transform:none}

    .module-content,
    .module-images-container,
    .module-slider-container,
    .module-video-container,
    .module-title-container,
    .module-goods-container,
    .module-article-container,
    .module-list-content,
    .module-list-content .item .module-item,
    .module-list-content .item .module-item .module-title,
    .module-list-content .item .module-item .module-price,
    .module-list-content .item .module-item .module-article-title {overflow: hidden;}
     
    /**
     * 模块类型样式 - 标题
     */
    .module-title-container{overflow:visible}
    .module-title-container .module-title-content{display:flex;align-items:center;width:100%;min-width:0}
    .module-title-container .title-main{font-size:16px;color:#666;display:inline-flex;align-items:center;min-width:0}
    .module-title-container .title-align-center .title-main,
    .module-title-container .title-align-right .title-main{flex:1;display:block;text-align:center}
    .module-title-container .title-align-right .title-main{text-align:right}
    .module-title-container .title-align-center .title-side,
    .module-title-container .title-align-right .title-side{margin-left:0}
    .module-title-container .title-main-image{max-width:100%}
    .module-title-container .title-main-image .title-main-img{height:32rpx;width:auto;max-width:100%;display:inline-block;vertical-align:middle}
    .module-title-container .title-main-icon{font-size:32rpx;line-height:1}
    .module-title-container .title-vice{color:#999;font-size:12px;margin-left:10px;min-width:0}
    .module-title-container .title-side{margin-left:auto;display:flex;align-items:center;flex-shrink:0}
    .module-title-container .more-content{position:static;margin-left:16rpx;font-size:12px;}
    .module-title-container .more-content-inner{display:inline-flex;align-items:center;gap:4rpx;}
    .module-title-container .keywords-inline{display:flex;align-items:center}
    .module-title-container .keywords-inline-item{margin-left:10px;font-size:12px;color:#666}
    .module-title-container .keywords-inline-item:first-child{margin-left:0}
    .module-title-container .keywords-drop{display:flex;align-items:center;justify-content:center;min-width:32px;min-height:32px}
    .layout-keywords-popup{position:relative;background:#fff;padding:24rpx 24rpx 40rpx;border-radius:16rpx 16rpx 0 0}
    .layout-keywords-popup-close{position:absolute;top:8rpx;right:8rpx;padding:16rpx}
    .layout-keywords-popup-scroll{max-height:60vh;padding-top:40rpx}
    .layout-keywords-popup-item{padding:24rpx 8rpx;font-size:28rpx;line-height:1.6;color:#333;border-bottom:1px solid #eee}

    /**
     * 热区 / 公告 / 富文本
     */
    .module-hot-zone-container{position:relative}
    .module-hot-zone-media{position:relative;width:100%;overflow:hidden;line-height:0}
    .module-hot-zone-media > .wh-auto,
    .module-hot-zone-media > .image{display:block;width:100%}
    .module-hot-zone-media .module-hot-zone-item{position:absolute;box-sizing:border-box}
    .module-notice-content{display:flex;align-items:center;gap:16rpx;min-height:72rpx;padding:0 16rpx;box-sizing:border-box}
    .module-notice-content.notice-style-text{align-items:flex-start;padding-top:16rpx;padding-bottom:16rpx}
    .module-notice-content .notice-title{flex-shrink:0;display:inline-flex;align-items:center}
    .module-notice-content .notice-title-image{max-width:100%}
    .module-notice-content .notice-title-image .notice-title-img{height:36rpx;width:auto;max-width:100%;display:inline-block;vertical-align:middle}
    .module-notice-content .notice-title-icon{font-size:36rpx;line-height:1}
    .module-notice-content .notice-swiper{flex:1;min-width:0;height:56rpx;overflow:hidden}
    .module-notice-content .notice-item{height:100%;line-height:1.4;overflow:hidden}
    .module-notice-content .notice-text{flex:1;min-width:0;line-height:1.6;white-space:pre-wrap;word-break:break-word}
    .module-notice-content .notice-more{flex-shrink:0;font-size:24rpx;color:#999}
    .module-nav{position:relative;z-index:8;overflow:visible}
    .module-nav-container{overflow:visible}
    /* 二级绝对定位在导航下方，外层 overflow:hidden 会把它裁掉；抬高层级盖住后续模块 */
    .layout-view.layout-nav-host,
    .layout-content-children.layout-nav-host,
    .layout-content-container.layout-nav-host,
    .layout-content.layout-nav-host,
    .module-content.layout-nav-host,
    .module-nav-container,
    .module-nav-container.has-screen-h{
        overflow:visible !important;
        z-index:8;
    }
    .layout-view.is-nav-popup-open,
    .layout-content-children.is-nav-popup-open,
    .layout-content-container.is-nav-popup-open,
    .layout-content.is-nav-popup-open,
    .module-content.is-nav-popup-open{
        position:relative;
        z-index:20;
    }
    .module-nav-container.has-screen-h{height:auto !important}
    .module-nav-scroll{width:100%;white-space:nowrap}
    .module-nav-list{display:inline-flex;align-items:center;gap:var(--layout-nav-gap, 0px);min-width:100%;box-sizing:border-box}
    .module-nav.layout-nav-overflow-wrap .module-nav-list{display:flex;flex-wrap:wrap;min-width:0;width:100%}
    /* 更多模式：导航横向滑动，更多固定在右侧 */
    .module-nav.layout-nav-overflow-more{display:flex;align-items:center;gap:var(--layout-nav-gap, 0px)}
    .module-nav.layout-nav-overflow-more .module-nav-scroll{flex:1;min-width:0;width:auto}
    .module-nav.layout-nav-overflow-more .module-nav-more{flex:none}
    .module-nav.layout-nav-align-center .module-nav-list{justify-content:center}
    .module-nav.layout-nav-align-right .module-nav-list{justify-content:flex-end}
    .module-nav-item{display:inline-flex;flex:none}
    .module-nav-item.is-nav-folded{display:none}
    .module-nav-more-panel{position:absolute;left:0;right:0;top:100%;z-index:21;margin-top:16rpx;padding:0;background:var(--layout-nav-more-bg, var(--layout-nav-sub-bg, #fff));border-width:var(--layout-nav-more-border-width, var(--layout-nav-sub-border-width, 1px));border-style:solid;border-color:var(--layout-nav-more-border, var(--layout-nav-sub-border, #ddd));box-shadow:0 6px 16px rgba(0,0,0,.08);box-sizing:border-box;overflow:visible}
    .module-nav-more-gap{position:absolute;left:0;right:0;top:calc(-9px - var(--layout-nav-more-border-width, var(--layout-nav-sub-border-width, 1px)) - 1px);height:calc(9px + var(--layout-nav-more-border-width, var(--layout-nav-sub-border-width, 1px)) + 1px)}
    .module-nav-more-arrow{position:absolute;left:32rpx;top:-6px;width:12px;height:12px;box-sizing:border-box;transform:rotate(45deg);clip-path:polygon(0 0, 0 100%, 100% 0);background:var(--layout-nav-more-bg, var(--layout-nav-sub-bg, #fff));border-right:0;border-bottom:0;border-top-width:var(--layout-nav-more-border-width, var(--layout-nav-sub-border-width, 1px));border-left-width:var(--layout-nav-more-border-width, var(--layout-nav-sub-border-width, 1px));border-top-style:var(--layout-nav-more-border-style, solid);border-left-style:var(--layout-nav-more-border-style, solid);border-top-color:var(--layout-nav-more-border, var(--layout-nav-sub-border, #ddd));border-left-color:var(--layout-nav-more-border, var(--layout-nav-sub-border, #ddd))}
    .module-nav.layout-nav-align-right .module-nav-more-arrow{left:auto;right:32rpx}
    .module-nav-more-group + .module-nav-more-group{border-top:1px solid rgba(0,0,0,.06)}
    .module-nav-more-title,.module-nav-more-link{padding:8px 14px;font-size:28rpx;line-height:1.4;color:var(--layout-nav-more-color, #333);box-sizing:border-box}
    .module-nav-more-sub{display:flex;flex-direction:column;gap:var(--layout-nav-child-gap, 0px);background-color:transparent}
    .module-nav-more-panel .module-nav-sub-link{display:block;padding:8px 14px 8px 30px;font-size:26rpx;color:var(--layout-nav-more-color, #333);background:transparent;border:0;border-radius:0;white-space:nowrap;text-align:left}
    @media (hover: hover) and (pointer: fine) and (min-width: 641px) {
        .module-nav-more-panel .module-nav-more-link:hover,
        .module-nav-more-panel .module-nav-sub-link:hover{color:var(--layout-nav-more-hover, var(--layout-nav-more-color, #333))}
    }
    .module-nav-row{display:flex;align-items:center;min-height:var(--layout-nav-row-min-height, 40px);font-size:var(--layout-nav-font-size, 28rpx);background:var(--layout-nav-bg, transparent);box-sizing:border-box}
    .module-nav-link{font-size:inherit;line-height:1.4;color:var(--layout-nav-color, #333);white-space:nowrap}
    .module-nav-arrow{display:inline-flex;align-items:center;justify-content:center;margin-left:var(--layout-nav-arrow-gap, 0px);color:var(--layout-nav-color, #333);transition:transform .2s ease}
    .module-nav-more .module-nav-arrow{margin-left:var(--layout-nav-more-arrow-gap, var(--layout-nav-arrow-gap, 0px))}
    .module-nav-arrow.is-open{transform:rotate(180deg)}
    .module-nav-more .module-nav-arrow{transform:none}
    .module-nav-sub{display:flex;flex-direction:column;gap:var(--layout-nav-child-gap, 0px);position:absolute;left:0;right:0;top:100%;z-index:20;margin-top:16rpx;padding:0;background:var(--layout-nav-sub-bg, #fff);border-width:var(--layout-nav-sub-border-width, 1px);border-style:solid;border-color:var(--layout-nav-sub-border, #ddd);box-shadow:0 6px 16px rgba(0,0,0,.08);box-sizing:border-box;overflow:visible}
    .module-nav-sub-arrow{position:absolute;left:32rpx;top:-6px;width:12px;height:12px;box-sizing:border-box;transform:rotate(45deg);clip-path:polygon(0 0, 0 100%, 100% 0);background:var(--layout-nav-sub-bg, #fff);border-right:0;border-bottom:0;border-top-width:var(--layout-nav-sub-border-width, 1px);border-left-width:var(--layout-nav-sub-border-width, 1px);border-top-style:var(--layout-nav-sub-border-style, solid);border-left-style:var(--layout-nav-sub-border-style, solid);border-top-color:var(--layout-nav-sub-border, #ddd);border-left-color:var(--layout-nav-sub-border, #ddd)}
    .module-nav.layout-nav-align-right .module-nav-sub-arrow{left:auto;right:32rpx}
    .module-nav-sub-link{padding:8px 14px;font-size:var(--layout-nav-child-font-size, 26rpx);line-height:1.4;color:var(--layout-nav-child-color, #666);background:var(--layout-nav-child-bg, transparent);box-sizing:border-box;text-align:left}
    .module-nav.layout-nav-sub-align-center .module-nav-sub-link{text-align:center}
    .module-nav.layout-nav-sub-align-right .module-nav-sub-link{text-align:right}
    .module-search-bar{display:flex;align-items:center;box-sizing:border-box;width:100%;min-height:80rpx;padding:0 8rpx 0 24rpx;border:1px solid #e5e5e5;border-radius:40rpx;background-color:#fff;color:#999}
    .module-search-input{flex:1;min-width:0;height:56rpx;margin:0;padding:0 12rpx;border:0;background:transparent;color:inherit;font-size:28rpx;line-height:56rpx}
    .module-search-btn{flex:none;display:inline-flex;align-items:center;justify-content:center;box-sizing:border-box;margin:0;padding:12rpx 28rpx;border-radius:32rpx;background-color:#1677ff;color:#fff;font-size:28rpx;line-height:1}
    .module-search-btn-img{display:block;width:32rpx;height:32rpx}
    .module-rich-text-container{overflow:hidden}
     
    /**
     * 模块内容基础样式
     */
    .layout-content .image,
    .layout-content .video{display:block;max-width:100%;max-height:100%}
     
    /**
     * 不展示滚动导航点
     */
    .layout-content .slides-rolling-not-dot{margin-bottom:0px}
     
    /**
     * 媒体文件固定大小
     */
    .module-fixed-doc{display:block;overflow:hidden;position:relative;}
    .module-fixed-doc-ent-width{width:100% !important;}
    .module-fixed-doc-ent-height{height:auto !important;}
    .module-fixed-doc-ent-auto{margin:0 auto !important;}
    /* 铺满：只做裁剪语义，禁止无高度时写死 height:100%（小程序会变成 0） */
    .module-fixed-doc-ent-cover{width:100% !important;height:auto !important;}
    /* 有明确高度时用 class is-fixed-height（小程序禁止 [style*=] 属性选择器） */
    .module-fixed-doc.is-fixed-height .module-fixed-doc-ent-height,
    .module-fixed-doc.is-fixed-height .module-fixed-doc-ent-cover,
    .module-images-content.is-fixed-height .module-fixed-doc-ent-height,
    .module-images-content.is-fixed-height .module-fixed-doc-ent-cover,
    .module-video-content.is-fixed-height .module-fixed-doc-ent-height,
    .module-video-content.is-fixed-height .module-fixed-doc-ent-cover,
    .is-fixed-height .module-fixed-doc-ent-height,
    .is-fixed-height .module-fixed-doc-ent-cover{
        width:100% !important;
        height:100% !important;
    }
    /* 容器高度：中屏默认，小屏 ≤640，大屏 ≥1025 */
    .has-screen-h{height:var(--mf-h-md) !important;overflow:hidden}
    .has-screen-h > image,
    .has-screen-h > img,
    .has-screen-h > video,
    .has-screen-h .layout-banner-image{width:100% !important;height:100% !important;display:block}
    @media only screen and (max-width:640px){
        .has-screen-h{height:var(--mf-h-sm, var(--mf-h-md)) !important}
    }
    @media only screen and (min-width:1025px){
        .has-screen-h{height:var(--mf-h-lg, var(--mf-h-md)) !important}
    }
    /* 视频：有默认/明确高度时，覆盖全局 height:auto，避免看不见 */
    .module-video-content .video.module-fixed-doc-ent-height,
    .module-video-content .video.module-fixed-doc-ent-cover{
        width:100% !important;
        height:100% !important;
    }

    /**
     * 图片魔方（新网格，对齐 Web layout.css）
     */
    .layout-module-images-magic-cube-grid{
        display:grid;
        width:100%;
        aspect-ratio:1 / 1;
        min-height:320rpx;
        box-sizing:border-box;
    }
    .layout-module-images-magic-cube-grid .item-module-magic-cube{
        position:relative;
        min-width:0;
        min-height:0;
        overflow:hidden;
    }
    .layout-module-images-magic-cube-grid .item-module-magic-cube-link{
        position:absolute;
        left:0;
        top:0;
        right:0;
        bottom:0;
        display:flex;
        align-items:center;
        justify-content:center;
        overflow:hidden;
    }
    /* 格子有固定尺寸，图片拉满盒，由 mode 控制 contain/cover；覆盖全局 height:auto !important */
    .layout-module-images-magic-cube-grid .item-module-magic-cube-link .image{
        display:block;
        width:100% !important;
        height:100% !important;
        max-width:100%;
        max-height:100%;
    }
    .layout-module-images-magic-cube-grid .item-module-magic-cube-link .image.module-fixed-doc-ent-auto{
        margin:0 auto !important;
    }
    .item-data-magic{min-width:0;max-width:100%;overflow:hidden;box-sizing:border-box;background:#fff}
    .item-data-magic .module-list-content,
    .item-data-magic .module-list-content .item,
    .item-data-magic .module-item{max-width:100%;box-sizing:border-box}
    .data-magic-video{display:block;max-width:100%;max-height:100%}
    .item-data-magic > .data-magic-video.is-fill{position:absolute;left:0;top:0;width:100% !important;height:100% !important}
    .item-data-magic > .image.module-fixed-doc-ent-width,
    .item-data-magic > .image.module-fixed-doc-ent-height,
    .item-data-magic > .image.module-fixed-doc-ent-cover{position:absolute;left:0;top:0;width:100% !important;height:100% !important}
    .data-magic-stack{height:100%;overflow:auto;box-sizing:border-box}
    .data-magic-card{display:flex;align-items:center;padding:12rpx;border-bottom:1px solid #f2f2f2}
    .data-magic-card-img{width:96rpx;height:96rpx;flex:0 0 auto;margin-right:12rpx}
    .data-magic-card-body{min-width:0;flex:1}
    .data-magic-card-title{display:block;font-size:26rpx;line-height:1.4;color:#333;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
    .data-magic-card-price{display:block;margin-top:4rpx;color:#e22c08;font-size:26rpx}
    .data-magic-html{height:100%;overflow:auto;box-sizing:border-box;padding:16rpx;font-size:26rpx;line-height:1.6}
    .module-custom-canvas{position:relative;width:100%;overflow:hidden}
    .module-custom-canvas-inner{position:absolute;left:0;top:0;right:0;bottom:0;width:100%;height:100%}
    .module-custom-ds-cell,.module-custom-ds-content{position:relative;box-sizing:border-box}
    .module-custom-ds-roll-wrap{position:relative;width:100%}
    .module-custom-ds-roll{width:100%}
    .module-custom-ds-roll-page{width:100%;height:100%;box-sizing:border-box}
    .module-custom-ds-indicator{position:absolute;z-index:5;display:flex;align-items:center;justify-content:center;gap:var(--roll-nav-gap, 6px);pointer-events:none;box-sizing:border-box}
    .module-custom-ds-indicator.is-pos-tl{top:var(--roll-nav-inset, 10px);left:var(--roll-nav-inset, 10px)}
    .module-custom-ds-indicator.is-pos-tc{top:var(--roll-nav-inset, 10px);left:50%;transform:translateX(-50%)}
    .module-custom-ds-indicator.is-pos-tr{top:var(--roll-nav-inset, 10px);right:var(--roll-nav-inset, 10px)}
    .module-custom-ds-indicator.is-pos-ml{top:50%;left:var(--roll-nav-inset, 10px);transform:translateY(-50%)}
    .module-custom-ds-indicator.is-pos-mr{top:50%;right:var(--roll-nav-inset, 10px);transform:translateY(-50%)}
    .module-custom-ds-indicator.is-pos-bl{bottom:var(--roll-nav-inset, 10px);left:var(--roll-nav-inset, 10px)}
    .module-custom-ds-indicator.is-pos-bc{bottom:var(--roll-nav-inset, 10px);left:50%;transform:translateX(-50%)}
    .module-custom-ds-indicator.is-pos-br{bottom:var(--roll-nav-inset, 10px);right:var(--roll-nav-inset, 10px)}
    .module-custom-ds-indicator.is-side{flex-direction:column}
    .module-custom-ds-indicator-dot{width:6px;height:6px;border-radius:50%;background:rgba(0,0,0,.2)}
    /* 数字指示器：不要用外层 gap（那是圆点间距），否则 1 / 3 会被拉开 */
    .module-custom-ds-indicator.is-number{display:inline-flex;flex-direction:row;flex-wrap:nowrap;white-space:nowrap;align-items:center;gap:0 !important}
    .module-custom-ds-indicator.is-number.is-side{flex-direction:row}
    .module-custom-ds-indicator.is-number .num-line{display:inline;white-space:nowrap;line-height:1}
    .module-custom-ds-indicator.is-number .cur,
    .module-custom-ds-indicator.is-number .sep,
    .module-custom-ds-indicator.is-number .total{display:inline;white-space:nowrap;margin:0;padding:0}
    .module-custom-ds-indicator.is-number .sep{margin:0}
    .module-custom-ds-indicator.is-progress{width:var(--roll-nav-w, 120px);max-width:calc(100% - var(--roll-nav-inset, 10px) * 2);height:var(--roll-nav-h, 3px);gap:0;overflow:hidden;border-radius:var(--roll-nav-radius, 2px);background:var(--roll-nav-color, rgba(0,0,0,.15));align-items:stretch}
    .module-custom-ds-indicator.is-progress.is-side{width:var(--roll-nav-h, 3px);max-width:none;height:var(--roll-nav-w, 120px);max-height:calc(100% - var(--roll-nav-inset, 10px) * 2);min-width:0;min-height:0}
    .module-custom-ds-indicator.is-progress .seg{position:relative;flex:1 1 0;min-width:0;min-height:0;height:100%;overflow:hidden}
    .module-custom-ds-indicator.is-progress.is-side .seg{width:100%;height:auto}
    .module-custom-ds-indicator.is-progress .seg .fill{position:absolute;left:0;top:0;right:0;bottom:0;background:var(--roll-nav-active, #1677ff);transform:scaleX(0);transform-origin:left center}
    .module-custom-ds-indicator.is-progress.is-side .seg .fill{transform:scaleY(0);transform-origin:center top}
    .module-custom-ds-indicator.is-progress .seg.is-done .fill{transform:scaleX(1)}
    .module-custom-ds-indicator.is-progress.is-side .seg.is-done .fill{transform:scaleY(1)}
    .module-custom-ds-indicator.is-progress .seg.is-on .fill:not(.is-run){transform:scaleX(1)}
    .module-custom-ds-indicator.is-progress.is-side .seg.is-on .fill:not(.is-run){transform:scaleY(1)}
    .module-custom-ds-indicator.is-progress .seg.is-on .fill.is-run{animation:layout-custom-progress-x var(--roll-wait, 3000ms) linear forwards}
    .module-custom-ds-indicator.is-progress.is-side .seg.is-on .fill.is-run{animation-name:layout-custom-progress-y}
    @keyframes layout-custom-progress-x{from{transform:scaleX(0)}to{transform:scaleX(1)}}
    @keyframes layout-custom-progress-y{from{transform:scaleY(0)}to{transform:scaleY(1)}}
    .module-custom-el{position:absolute;box-sizing:border-box}
    .module-custom-el-img-wrap{width:100%;height:100%;overflow:hidden}
    .module-custom-el-img{display:block;width:100%;height:100%}
    .module-custom-el-text{width:100%;height:100%;overflow:hidden}
    .module-custom-el-line,.module-custom-el-panel{width:100%;height:100%}
    .module-custom-el-icon{width:100%;height:100%}
    .module-custom-el-group-inner{position:relative;width:100%;height:100%;overflow:hidden;box-sizing:border-box}
    .module-custom-el-group-inner.is-h-scroll{overflow:hidden}
    .module-custom-el-group-content{position:relative;width:100%;height:100%;box-sizing:border-box}
    .module-custom-el-group-grid{box-sizing:border-box}
    .module-custom-el-group-cell{box-sizing:border-box}
    .module-custom-el-group-grid .module-custom-el-group-cell:last-child{margin-right:0 !important}
    .module-custom-el-group-item{position:relative;width:100%;box-sizing:border-box;overflow:hidden}
    .module-custom-ds-grid{width:100%}
    .module-custom-ds-cell{box-sizing:border-box}
    .item-data-magic .data-magic-module{width:100%;height:100%;min-width:0;min-height:0;overflow:hidden;box-sizing:border-box}
    .item-data-magic .data-magic-module.is-list{position:absolute;left:0;top:0;right:0;bottom:0;width:auto;height:auto;display:flex;flex-direction:column;overflow:hidden}
    .item-data-magic .data-magic-list-scroll{flex:1 1 auto;width:100%;height:0;min-height:0}
    .item-data-magic .data-magic-list-scroll .uni-scroll-view{height:100%;overflow-x:hidden;overflow-y:auto}
    .item-data-magic .data-magic-list-scroll .uni-scroll-view-content{height:auto !important;min-height:100%}
    .item-data-magic .data-magic-list-scroll,
    .item-data-magic .data-magic-list-scroll .uni-scroll-view,
    .item-data-magic .data-magic-list-scroll .uni-scroll-view-content{scrollbar-width:none;-ms-overflow-style:none}
    /* #ifdef H5 */
    .item-data-magic .data-magic-list-scroll ::-webkit-scrollbar,
    .item-data-magic .data-magic-list-scroll .uni-scroll-view::-webkit-scrollbar{display:none;width:0;height:0;background:transparent}
    /* #endif */
    .item-data-magic .is-leftright.module-list-content{display:flex;flex-wrap:wrap;width:100%;overflow:hidden}
    .item-data-magic .is-leftright.module-list-content .item{float:none;box-sizing:border-box}
    .item-data-magic .is-leftright .module-item{display:flex;align-items:flex-start;width:100%;overflow:hidden;box-sizing:border-box}
    .item-data-magic .is-leftright .module-item > .fl{float:none}
    .item-data-magic .is-leftright .module-item > .fl:first-child{flex:0 0 auto;max-width:46%;overflow:hidden}
    .item-data-magic .is-leftright .module-fixed-doc-ent-width,
    .item-data-magic .is-leftright .module-fixed-doc-ent-height,
    .item-data-magic .is-leftright .module-fixed-doc-ent-cover,
    .item-data-magic .is-leftright .module-item > .fl:first-child .image{position:relative;display:block;width:100% !important;height:100% !important;overflow:hidden;object-fit:cover}
    /* #ifdef H5 */
    .item-data-magic .is-leftright .module-item > .fl:first-child uni-image{display:block;width:100% !important;height:100% !important;object-fit:cover;position:relative;overflow:hidden}
    .item-data-magic .is-leftright .module-item > .fl:first-child uni-image > img,
    .item-data-magic .is-leftright .module-item > .fl:first-child uni-image > div,
    .item-data-magic .is-leftright .module-item > .fl:first-child .image img{position:absolute;left:0;top:0;width:100% !important;height:100% !important;object-fit:cover}
    /* #endif */
    .item-data-magic .is-leftright .module-item > .fl:last-child{flex:1;min-width:0;width:auto !important;margin-left:8px}
    .item-data-magic .is-leftright .module-title{min-height:0;height:auto;max-height:2.8em}
    .item-data-magic .data-magic-module.is-rolling{position:absolute;left:0;top:0;right:0;bottom:0;width:auto;height:auto;overflow:hidden}
    .item-data-magic .is-rolling .module-list-rolling,
    .item-data-magic .is-rolling .module-list-rolling-scroll,
    .item-data-magic .is-rolling .module-list-rolling .uni-scroll-view{overflow-x:auto;overflow-y:hidden}
    .item-data-magic .is-rolling .layout-rolling-item{width:var(--dmc-roll-w) !important;max-width:100% !important;overflow:hidden;box-sizing:border-box}
    .item-data-magic .is-rolling .layout-rolling-item .item-info{overflow:visible}
    .item-data-magic .dmc-list-photo,
    .item-data-magic .dmc-roll-photo{position:relative;display:block;width:100%;overflow:hidden}
    .item-data-magic .dmc-list-photo > .dmc-photo-img,
    .item-data-magic .dmc-roll-photo > .dmc-photo-img{position:relative !important;left:auto !important;top:auto !important;display:block !important;max-width:100% !important;max-height:none !important}
    /* 商品图跟卡片走：H5 的 image 内层是标签，小程序组件样式不能写标签选择器 */
    .layout-goods-list .goods-photo{display:block;width:100%;overflow:hidden;position:relative;line-height:0}
    .layout-goods-list .goods-photo .goods-photo-img{display:block !important;width:100% !important;max-width:100% !important}
    /* #ifdef H5 */
    .item-data-magic .dmc-list-photo > uni-image,
    .item-data-magic .dmc-roll-photo > uni-image{position:relative !important;left:auto !important;top:auto !important;display:block !important;max-width:100% !important;max-height:none !important}
    .layout-goods-list .goods-photo uni-image{display:block !important;width:100% !important;max-width:100% !important}
    .layout-goods-list .goods-photo uni-image > img,
    .layout-goods-list .goods-photo uni-image > div{position:absolute !important;left:0 !important;top:0 !important;width:100% !important;height:100% !important;object-fit:cover !important}
    /* #endif */
    
    /**
     * 滚动列表
     */
    .layout-banner{position:relative;width:100%}
    .layout-banner-slide{width:100%}
    .layout-banner-slide.is-mirror-x{transform:scaleX(-1)}
    .layout-banner-slide.is-mirror-x .layout-banner-image{transform:scaleX(-1)}
    .layout-banner-slide.is-mirror-y{transform:scaleY(-1)}
    .layout-banner-slide.is-mirror-y .layout-banner-image{transform:scaleY(-1)}
    .layout-banner-swiper{width:100% !important;display:block}
    .layout-banner-image{width:100% !important;display:block}
    .layout-banner-stage{position:relative;overflow:hidden;width:100%;min-height:120rpx}
    .layout-banner-stage .layout-banner-image{width:100% !important;opacity:0;position:absolute;left:0;top:0;transition:opacity .45s ease}
    .layout-banner-stage .layout-banner-image.on{opacity:1;position:relative}
    .layout-rolling-item .image{width:100% !important;max-width:100%;display:block}
    /* #ifdef H5 */
    .layout-banner uni-image,
    .layout-banner uni-image > img,
    .layout-banner uni-image > div{width:100% !important;height:100% !important}
    /* #endif */
    @keyframes layout-progress-x{from{transform:scaleX(0)}to{transform:scaleX(1)}}
    @keyframes layout-progress-y{from{transform:scaleY(0)}to{transform:scaleY(1)}}
    .layout-banner.is-flip .layout-banner-stage image.on{animation:layout-banner-flip-x .55s ease}
    .layout-banner.is-flip.is-flip-y .layout-banner-stage image.on{animation:layout-banner-flip-y .55s ease}
    @keyframes layout-banner-flip-x{from{transform:perspective(900px) rotateY(75deg);opacity:.2}to{transform:none;opacity:1}}
    @keyframes layout-banner-flip-y{from{transform:perspective(900px) rotateX(75deg);opacity:.2}to{transform:none;opacity:1}}
    .layout-banner.is-rise .layout-banner-stage .layout-banner-image,
    .layout-banner.is-cover .layout-banner-stage .layout-banner-image,
    .layout-banner.is-cube .layout-banner-stage .layout-banner-image,
    .layout-banner.is-card .layout-banner-stage .layout-banner-image{transition:none}
    .layout-banner.is-zoom .layout-banner-stage .on{animation:layout-banner-zoom .6s ease both;z-index:2}
    .layout-banner.is-rise .layout-banner-stage .on{animation:layout-banner-rise .6s ease both;z-index:2}
    .layout-banner.is-rise .layout-banner-stage .leave{opacity:1;z-index:1;position:absolute;left:0;top:0;width:100%;height:100%}
    @keyframes layout-banner-zoom{from{transform:scale(.8);opacity:.15}to{transform:none;opacity:1}}
    @keyframes layout-banner-rise{from{transform:translateY(32%);opacity:.15}to{transform:none;opacity:1}}
    .layout-banner.is-cover .layout-banner-stage .on,
    .layout-banner.is-cube .layout-banner-stage .on,
    .layout-banner.is-card .layout-banner-stage .on,
    .layout-banner.is-cover .layout-banner-stage .leave,
    .layout-banner.is-cube .layout-banner-stage .leave,
    .layout-banner.is-card .layout-banner-stage .leave{opacity:1}
    .layout-banner.is-cover .layout-banner-stage .on,
    .layout-banner.is-cube .layout-banner-stage .on,
    .layout-banner.is-card .layout-banner-stage .on{z-index:2}
    .layout-banner.is-cover .layout-banner-stage .leave,
    .layout-banner.is-cube .layout-banner-stage .leave,
    .layout-banner.is-card .layout-banner-stage .leave{z-index:1;height:100%}
    .layout-banner.is-cover .layout-banner-stage .on{animation:layout-banner-cover-rtl .6s ease both}
    .layout-banner.is-cover.is-dir-ltr .layout-banner-stage .on{animation-name:layout-banner-cover-ltr}
    .layout-banner.is-cover.is-dir-ttb .layout-banner-stage .on{animation-name:layout-banner-cover-ttb}
    .layout-banner.is-cover.is-dir-btt .layout-banner-stage .on{animation-name:layout-banner-cover-btt}
    @keyframes layout-banner-cover-rtl{from{transform:translateX(100%)}to{transform:none}}
    @keyframes layout-banner-cover-ltr{from{transform:translateX(-100%)}to{transform:none}}
    @keyframes layout-banner-cover-ttb{from{transform:translateY(-100%)}to{transform:none}}
    @keyframes layout-banner-cover-btt{from{transform:translateY(100%)}to{transform:none}}
    .layout-banner.is-cube .layout-banner-stage{perspective:1200px}
    .layout-banner.is-cube .layout-banner-stage .on{transform-origin:left center;animation:layout-banner-cube-in-rtl .6s ease both}
    .layout-banner.is-cube .layout-banner-stage .leave{transform-origin:right center;animation:layout-banner-cube-out-rtl .6s ease both}
    .layout-banner.is-cube.is-dir-ltr .layout-banner-stage .on{transform-origin:right center;animation-name:layout-banner-cube-in-ltr}
    .layout-banner.is-cube.is-dir-ltr .layout-banner-stage .leave{transform-origin:left center;animation-name:layout-banner-cube-out-ltr}
    .layout-banner.is-cube.is-dir-ttb .layout-banner-stage .on{transform-origin:center bottom;animation-name:layout-banner-cube-in-ttb}
    .layout-banner.is-cube.is-dir-ttb .layout-banner-stage .leave{transform-origin:center top;animation-name:layout-banner-cube-out-ttb}
    .layout-banner.is-cube.is-dir-btt .layout-banner-stage .on{transform-origin:center top;animation-name:layout-banner-cube-in-btt}
    .layout-banner.is-cube.is-dir-btt .layout-banner-stage .leave{transform-origin:center bottom;animation-name:layout-banner-cube-out-btt}
    @keyframes layout-banner-cube-in-rtl{from{transform:translateX(100%) rotateY(90deg)}to{transform:none}}
    @keyframes layout-banner-cube-out-rtl{from{transform:none}to{transform:translateX(-100%) rotateY(-90deg)}}
    @keyframes layout-banner-cube-in-ltr{from{transform:translateX(-100%) rotateY(-90deg)}to{transform:none}}
    @keyframes layout-banner-cube-out-ltr{from{transform:none}to{transform:translateX(100%) rotateY(90deg)}}
    @keyframes layout-banner-cube-in-ttb{from{transform:translateY(-100%) rotateX(90deg)}to{transform:none}}
    @keyframes layout-banner-cube-out-ttb{from{transform:none}to{transform:translateY(100%) rotateX(-90deg)}}
    @keyframes layout-banner-cube-in-btt{from{transform:translateY(100%) rotateX(-90deg)}to{transform:none}}
    @keyframes layout-banner-cube-out-btt{from{transform:none}to{transform:translateY(-100%) rotateX(90deg)}}
    .layout-banner.is-card .layout-banner-stage .on{animation:layout-banner-card-rtl .6s ease both}
    .layout-banner.is-card.is-dir-ltr .layout-banner-stage .on{animation-name:layout-banner-card-ltr}
    .layout-banner.is-card.is-dir-ttb .layout-banner-stage .on{animation-name:layout-banner-card-ttb}
    .layout-banner.is-card.is-dir-btt .layout-banner-stage .on{animation-name:layout-banner-card-btt}
    @keyframes layout-banner-card-rtl{from{transform:translateX(64%) rotate(7deg) scale(.94)}to{transform:none}}
    @keyframes layout-banner-card-ltr{from{transform:translateX(-64%) rotate(-7deg) scale(.94)}to{transform:none}}
    @keyframes layout-banner-card-ttb{from{transform:translateY(-64%) rotate(-6deg) scale(.94)}to{transform:none}}
    @keyframes layout-banner-card-btt{from{transform:translateY(64%) rotate(6deg) scale(.94)}to{transform:none}}
    .layout-banner-dots,.layout-banner-fraction,.layout-banner-progress{position:absolute;z-index:5}
    .layout-banner.is-pos-tl .layout-banner-dots,.layout-banner.is-pos-tl .layout-banner-fraction,.layout-banner.is-pos-tl .layout-banner-progress{top:var(--roll-nav-inset, 10px);left:var(--roll-nav-inset, 10px)}
    .layout-banner.is-pos-tc .layout-banner-dots,.layout-banner.is-pos-tc .layout-banner-fraction,.layout-banner.is-pos-tc .layout-banner-progress{top:var(--roll-nav-inset, 10px);left:50%;transform:translateX(-50%)}
    .layout-banner.is-pos-tr .layout-banner-dots,.layout-banner.is-pos-tr .layout-banner-fraction,.layout-banner.is-pos-tr .layout-banner-progress{top:var(--roll-nav-inset, 10px);right:var(--roll-nav-inset, 10px)}
    .layout-banner.is-pos-ml .layout-banner-dots,.layout-banner.is-pos-ml .layout-banner-fraction,.layout-banner.is-pos-ml .layout-banner-progress{top:50%;left:var(--roll-nav-inset, 10px);transform:translateY(-50%)}
    .layout-banner.is-pos-mr .layout-banner-dots,.layout-banner.is-pos-mr .layout-banner-fraction,.layout-banner.is-pos-mr .layout-banner-progress{top:50%;right:var(--roll-nav-inset, 10px);transform:translateY(-50%)}
    .layout-banner.is-pos-bl .layout-banner-dots,.layout-banner.is-pos-bl .layout-banner-fraction,.layout-banner.is-pos-bl .layout-banner-progress{bottom:var(--roll-nav-inset, 10px);left:var(--roll-nav-inset, 10px)}
    .layout-banner.is-pos-bc .layout-banner-dots,.layout-banner.is-pos-bc .layout-banner-fraction,.layout-banner.is-pos-bc .layout-banner-progress{bottom:var(--roll-nav-inset, 10px);left:50%;transform:translateX(-50%)}
    .layout-banner.is-pos-br .layout-banner-dots,.layout-banner.is-pos-br .layout-banner-fraction,.layout-banner.is-pos-br .layout-banner-progress{bottom:var(--roll-nav-inset, 10px);right:var(--roll-nav-inset, 10px)}
    .layout-banner-progress{display:flex;flex-direction:row;align-items:stretch;width:var(--roll-nav-w, 120px);max-width:calc(100% - var(--roll-nav-inset, 10px) * 2);height:var(--roll-nav-h, 3px);min-width:0;overflow:hidden;box-sizing:border-box;background:var(--roll-nav-color, rgba(255,255,255,.35));border-radius:var(--roll-nav-radius, 2px)}
    .layout-banner-progress.is-vertical{flex-direction:column;width:var(--roll-nav-h, 3px);max-width:none;height:var(--roll-nav-w, 120px);max-height:calc(100% - var(--roll-nav-inset, 10px) * 2);min-height:0}
    .layout-banner-progress-seg{position:relative;flex:1 1 0;min-width:0;height:100%;margin:0;background:transparent;overflow:hidden}
    .layout-banner-progress.is-vertical .layout-banner-progress-seg{width:100%;height:auto;min-height:0;margin:0}
    .layout-banner-progress-fill{position:absolute;left:0;top:0;right:0;bottom:0;background:var(--roll-nav-active, #fff);transform:scaleX(0);transform-origin:left center}
    .layout-banner-progress.is-vertical .layout-banner-progress-fill{transform:scaleY(0);transform-origin:center top}
    .layout-banner-progress-seg.is-done .layout-banner-progress-fill{transform:scaleX(1)}
    .layout-banner-progress.is-vertical .layout-banner-progress-seg.is-done .layout-banner-progress-fill{transform:scaleY(1)}
    .layout-banner-progress-seg.is-on .layout-banner-progress-fill.is-run{animation:layout-progress-x var(--roll-wait, 3000ms) linear forwards}
    .layout-banner-progress.is-vertical .layout-banner-progress-seg.is-on .layout-banner-progress-fill.is-run{animation-name:layout-progress-y}
    .layout-banner-fraction{font-size:24rpx;line-height:1.2;color:rgba(255,255,255,.75);background:rgba(0,0,0,.45);border-radius:20px;padding:6px 10px}
    .layout-banner-dots{display:flex;flex-direction:row;justify-content:center;align-items:center}
    .layout-banner-dots.is-progress{padding-left:24rpx;padding-right:24rpx}
    .layout-banner-dot{width:12rpx;height:12rpx;border-radius:50%;background:rgba(0,0,0,.22);margin:0 6rpx;text-align:center;font-size:22rpx;line-height:28rpx}
    .layout-banner-dots.is-line .layout-banner-dot{width:18rpx;height:6rpx;border-radius:6rpx}
    .layout-banner-dots.is-line .layout-banner-dot.active{width:36rpx}
    .layout-banner-dots.is-line.is-vertical{flex-direction:column}
    .layout-banner-dots.is-line.is-vertical .layout-banner-dot{width:6rpx;height:18rpx;margin:6rpx 0}
    .layout-banner-dots.is-line.is-vertical .layout-banner-dot.active{width:6rpx;height:36rpx}
    .layout-banner-dots.is-progress .layout-banner-dot{flex:1;width:auto;height:6rpx;border-radius:6rpx}
    .layout-banner-fraction .cur{color:#fff}
    .layout-rolling-item{overflow:hidden;transition:transform .35s ease}
    .layout-rolling-item.is-roll-on{transform:scale(1.06);z-index:2}
    .layout-coupon{display:flex;flex-direction:row;overflow:auto}
    .layout-coupon.is-theme-3{overflow:visible}
    .layout-coupon.is-theme-4{overflow:hidden}
    .layout-coupon.is-theme-3{flex-direction:column}
    .layout-coupon.is-theme-4{align-items:center}
    .layout-coupon-empty{width:100%;padding:24rpx 0;color:#999;font-size:24rpx;text-align:center}
    .layout-coupon-item{position:relative;flex:0 0 auto;box-sizing:border-box;overflow:hidden;color:#fff}
    .layout-coupon-item.is-off{opacity:.55}
    .layout-coupon-unit{font-size:24rpx;font-weight:500}
    .layout-coupon-name,.layout-coupon-desc,.layout-coupon-limit{display:block;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
    .layout-coupon.is-theme-1 .layout-coupon-item{width:184rpx;padding:12rpx 12rpx 16rpx;border-radius:24rpx;text-align:center}
    .layout-coupon.is-theme-1 .layout-coupon-face{display:block;padding:16rpx 8rpx 12rpx}
    .layout-coupon.is-theme-1 .layout-coupon-name{font-size:22rpx}
    .layout-coupon.is-theme-1 .layout-coupon-price{display:block;box-sizing:border-box;max-width:100%;margin-right:auto;margin-left:auto;text-align:center;font-size:44rpx;line-height:1.1}
    .layout-coupon.is-theme-1 .layout-coupon-btn{display:inline-block;margin-top:12rpx;padding:12rpx 32rpx;border-radius:40rpx;background:#fff;color:#d2364c;font-size:22rpx;line-height:1.6}
    .layout-coupon.is-theme-2{padding:20rpx;border-radius:32rpx;background-size:cover;background-position:center;background-repeat:no-repeat}
    .layout-coupon.is-theme-2 .layout-coupon-item{display:flex;flex-direction:column;align-items:center;justify-content:space-between;width:192rpx;min-height:248rpx;padding:16rpx;border-radius:16rpx;background:#fff;color:#666;text-align:center}
    .layout-coupon.is-theme-2 .layout-coupon-price,.layout-coupon.is-theme-2 .layout-coupon-name,.layout-coupon.is-theme-2 .layout-coupon-desc{width:100%;text-align:center}
    .layout-coupon.is-theme-2 .layout-coupon-price{color:#e23d3c;font-size:44rpx;line-height:1.1}
    .layout-coupon.is-theme-2 .layout-coupon-name{color:#333;font-size:24rpx}
    .layout-coupon.is-theme-2 .layout-coupon-desc{color:#999;font-size:22rpx}
    .layout-coupon.is-theme-2 .layout-coupon-btn{align-self:center;padding:12rpx 32rpx;border-radius:40rpx;background:#e23d3c;color:#fff;font-size:22rpx;line-height:1.6;text-align:center}
    .layout-coupon.is-theme-3 .layout-coupon-item{display:flex;flex-direction:row;align-items:stretch;width:100%;max-width:100%;min-height:176rpx;padding:16rpx;overflow:hidden;border-radius:32rpx}
    .layout-coupon.is-theme-3 .layout-coupon-main{display:flex;flex:1;flex-direction:row;align-items:center;min-width:0;padding:16rpx 20rpx;border-radius:20rpx;background:#fff7f2}
    .layout-coupon.is-theme-3 .layout-coupon-side{display:flex;align-items:center;justify-content:center;width:192rpx;border-right-width:1px;border-right-style:dashed}
    .layout-coupon.is-theme-3 .layout-coupon-price{font-size:56rpx}
    .layout-coupon.is-theme-3 .layout-coupon-copy{flex:1;min-width:0;padding-left:20rpx;text-align:center}
    .layout-coupon.is-theme-3 .layout-coupon-name{font-size:32rpx}
    .layout-coupon.is-theme-3 .layout-coupon-desc,.layout-coupon.is-theme-3 .layout-coupon-limit{color:#999;font-size:24rpx}
    .layout-coupon.is-theme-3.is-scroll{flex-direction:column;overflow:hidden}
    .layout-coupon-hscroll{width:100%;white-space:nowrap}
    .layout-coupon-hscroll.is-column{white-space:normal}
    .layout-coupon-hscroll-row{display:inline-flex;flex-direction:row;flex-wrap:nowrap;vertical-align:top}
    .layout-coupon-hscroll-row.is-column{display:flex;flex-direction:column;width:100%}
    .layout-coupon.is-theme-3.is-scroll .layout-coupon-item{width:560rpx;max-width:none;flex:0 0 auto}
    .layout-coupon.is-theme-3 .layout-coupon-btn{position:relative;display:flex;align-items:center;justify-content:center;overflow:visible;min-width:144rpx;padding:12rpx 24rpx;font-size:32rpx}
    .layout-coupon.is-theme-3 .layout-coupon-btn-arc{position:absolute;z-index:0;top:50%;left:-32rpx;width:320rpx;height:320rpx;margin-top:-160rpx;border-radius:50%}
    .layout-coupon.is-theme-3 .layout-coupon-btn-text{position:relative;z-index:1}
    .layout-coupon.is-theme-4 .layout-coupon-track{flex:1;align-self:center;width:0;min-width:0;white-space:nowrap}
    .layout-coupon.is-theme-4 .layout-coupon-hscroll-row{display:inline-flex;flex-direction:row;flex-wrap:nowrap;align-items:center;vertical-align:middle}
    .layout-coupon.is-theme-4 .layout-coupon-item{display:flex;flex-direction:column;align-items:center;justify-content:flex-end;width:156rpx;height:172rpx;padding:12rpx;border-radius:20rpx;background:#fff;color:#666;text-align:center}
    .layout-coupon.is-theme-4 .layout-coupon-type{margin-bottom:4rpx;font-size:22rpx}
    .layout-coupon.is-theme-4 .layout-coupon-price{margin-right:auto;margin-left:auto;font-size:40rpx;line-height:1.1;text-align:center}
    .layout-coupon.is-theme-4 .layout-coupon-name{font-size:22rpx}
    .layout-coupon-claim{position:relative;z-index:1;display:flex;flex:0 0 264rpx;flex-direction:column;align-items:center;justify-content:center;align-self:stretch;overflow:visible;padding:16rpx;border-radius:0;color:#fff;text-align:center}
    .layout-coupon-claim-arc{position:absolute;z-index:0;left:-36rpx;top:50%;width:360rpx;height:360rpx;margin-top:-180rpx;border-radius:50%}
    .layout-coupon-claim-title,.layout-coupon-claim-desc,.layout-coupon-claim-btn{position:relative;z-index:1}
    .layout-coupon-claim-title{font-size:32rpx}
    .layout-coupon-claim-desc{margin-top:8rpx;font-size:24rpx}
    .layout-coupon-claim-btn{margin-top:16rpx;padding:12rpx 32rpx;border-radius:40rpx;background:#fff;color:#e23d3c;font-size:24rpx;line-height:1.6}
    .layout-coupon.is-theme-5 .layout-coupon-item{width:264rpx;min-height:136rpx}
    .layout-coupon.is-theme-5 .layout-coupon-face{position:absolute;z-index:1;left:0;top:0;right:104rpx;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;background:#ffecec;-webkit-mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx);mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx)}
    .layout-coupon.is-theme-5 .layout-coupon-price{font-size:40rpx}
    .layout-coupon.is-theme-5 .layout-coupon-name{font-size:24rpx}
    .layout-coupon.is-theme-5 .layout-coupon-btn{position:absolute;z-index:2;top:0;right:0;bottom:0;display:flex;align-items:center;justify-content:center;box-sizing:border-box;width:104rpx;padding:16rpx 16rpx 16rpx 24rpx;border-radius:0 16rpx 16rpx 0;font-size:24rpx;line-height:1;letter-spacing:4rpx;white-space:nowrap;writing-mode:vertical-rl;text-orientation:mixed}
    .layout-coupon.is-theme-6 .layout-coupon-item{width:264rpx;padding:12rpx;border-radius:24rpx;text-align:center}
    .layout-coupon.is-theme-6 .layout-coupon-face{position:relative;display:block;padding:16rpx 16rpx 12rpx;overflow:hidden;border-radius:16rpx;background:#fff;-webkit-mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx), radial-gradient(circle at right center, transparent 12rpx, #000 14rpx);-webkit-mask-position:left center, right center;-webkit-mask-size:51% 100%, 51% 100%;-webkit-mask-repeat:no-repeat;mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx), radial-gradient(circle at right center, transparent 12rpx, #000 14rpx);mask-position:left center, right center;mask-size:51% 100%, 51% 100%;mask-repeat:no-repeat}
    .layout-coupon.is-theme-6 .layout-coupon-price{margin-right:auto;margin-left:auto;font-size:44rpx}
    .layout-coupon.is-theme-6 .layout-coupon-name{font-size:24rpx}
    .layout-coupon.is-theme-6 .layout-coupon-btn{display:block;padding:12rpx 32rpx;font-size:26rpx}
    .layout-coupon.is-theme-7 .layout-coupon-item{display:flex;flex-direction:row;align-items:stretch;width:336rpx;min-height:128rpx;overflow:hidden;border-radius:20rpx;background:linear-gradient(90deg,#F8E7C0 0%,#E0B56A 100%);-webkit-mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx), radial-gradient(circle at right center, transparent 12rpx, #000 14rpx);-webkit-mask-position:left center, right center;-webkit-mask-size:51% 100%, 51% 100%;-webkit-mask-repeat:no-repeat;mask-image:radial-gradient(circle at left center, transparent 12rpx, #000 14rpx), radial-gradient(circle at right center, transparent 12rpx, #000 14rpx);mask-position:left center, right center;mask-size:51% 100%, 51% 100%;mask-repeat:no-repeat}
    .layout-coupon.is-theme-7 .layout-coupon-copy{display:flex;flex:1;flex-direction:column;justify-content:center;min-width:0;padding:16rpx 20rpx}
    .layout-coupon.is-theme-7 .layout-coupon-price{text-align:center;font-size:44rpx}
    .layout-coupon.is-theme-7 .layout-coupon-name{text-align:center;font-size:24rpx;opacity:.9}
    .layout-coupon.is-theme-7 .layout-coupon-btn{display:flex;align-items:center;justify-content:center;box-sizing:border-box;width:96rpx;padding:12rpx 20rpx;font-size:24rpx;line-height:1;letter-spacing:4rpx;text-align:center;white-space:nowrap;writing-mode:vertical-rl;text-orientation:mixed}
</style>
