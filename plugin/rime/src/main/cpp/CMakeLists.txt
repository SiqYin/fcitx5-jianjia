cmake_minimum_required(VERSION 3.18)

project(fcitx5-android-plugin-rime VERSION ${VERSION_NAME})

# For reproducible build
add_link_options("LINKER:--hash-style=gnu,--build-id=none")

# prefab dependency
find_package(fcitx5 REQUIRED CONFIG)
get_target_property(FCITX5_CMAKE_MODULES fcitx5::cmake INTERFACE_INCLUDE_DIRECTORIES)
set(CMAKE_MODULE_PATH ${FCITX5_CMAKE_MODULES} ${CMAKE_MODULE_PATH})

find_package(ECM MODULE)
find_package(Fcitx5Core MODULE)
find_package(Fcitx5Module MODULE)

set(Rime_VERSION "1.12.0")
set(Rime_dependencies
        log # glog links to android log
        "${PREBUILT_DIR}/glog/${ANDROID_ABI}/lib/libglog.a"
        "${PREBUILT_DIR}/leveldb/${ANDROID_ABI}/lib/libleveldb.a"
        "${PREBUILT_DIR}/lua/${ANDROID_ABI}/lib/liblua_static.a"
        "${PREBUILT_DIR}/marisa/${ANDROID_ABI}/lib/libmarisa.a"
        "${PREBUILT_DIR}/opencc/${ANDROID_ABI}/lib/libopencc.a"
        "${PREBUILT_DIR}/yaml-cpp/${ANDROID_ABI}/lib/libyaml-cpp.a"
        )

add_library(Rime_static STATIC IMPORTED)
set_target_properties(Rime_static PROPERTIES
        IMPORTED_LOCATION "${PREBUILT_DIR}/librime/${ANDROID_ABI}/lib/librime.a"
        INTERFACE_INCLUDE_DIRECTORIES "${PREBUILT_DIR}/librime/${ANDROID_ABI}/include"
        INTERFACE_LINK_LIBRARIES "${Rime_dependencies}"
        )

# https://github.com/rime/librime/blob/1.9.0/src/rime_api.h#L663
# https://stackoverflow.com/questions/805555/ld-linker-question-the-whole-archive-option
# https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html#link-features
set(RIME_TARGET $<LINK_LIBRARY:WHOLE_ARCHIVE,Rime_static>)
set(RIME_DATA_DIR "${CMAKE_INSTALL_DATADIR}/rime-data")
add_subdirectory(fcitx5-rime)

install(FILES
        "default.yaml"
        "rime-essay/essay.txt"
        "rime-prelude/key_bindings.yaml"
        "rime-prelude/punctuation.yaml"
        "rime-prelude/symbols.yaml"
        # 下列 luna_pinyin 文件不在 schema_list（菜单不出现），
        # 但西安话两方案的反查（反引号普通话拼音）依赖它们编译词典，必须保留
        "rime-luna-pinyin/luna_pinyin.dict.yaml"
        "rime-luna-pinyin/luna_pinyin.schema.yaml"
        "rime-luna-pinyin/luna_quanpin.schema.yaml"
        "rime-luna-pinyin/pinyin.yaml"
        DESTINATION "${FCITX_INSTALL_DATADIR}/rime-data"
        COMPONENT prebuilt-assets
        )

# 共享搜狗词表：CI 在编译前用 scripts/gen_sogou_codes.py 补全拼音码列，
# 预编译产物 luna_pinyin.sogou.table.bin 里的 dict_file_checksum 按补码后文件计算。
# 这里优先安装 CI 生成的 rime-xinganhua/build-src/ 版本，避免设备端重编。
set(SOGOU_DICT_SRC "rime-xinganhua/luna_pinyin.sogou.dict.yaml")
if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/rime-xinganhua/build-src/luna_pinyin.sogou.dict.yaml")
    set(SOGOU_DICT_SRC "rime-xinganhua/build-src/luna_pinyin.sogou.dict.yaml")
    message(STATUS "Using pinyin-coded sogou dict from build-src/")
else ()
    message(WARNING "Pinyin-coded sogou dict not found in build-src/; "
            "shipping the raw upstream dict will force on-device recompilation")
endif ()

# xinganhua (西安话·关中片) scheme files + shared sogou dict
install(FILES
        "rime-xinganhua/chengqyu.schema.yaml"
        "rime-xinganhua/chengqyu.dict.yaml"
        "rime-xinganhua/chengqyu.word.dict.yaml"
        "rime-xinganhua/nanjiao.schema.yaml"
        "rime-xinganhua/nanjiao.dict.yaml"
        "rime-xinganhua/nanjiao.word.dict.yaml"
        "${SOGOU_DICT_SRC}"
        "rime-xinganhua/luna_pinyin.sogou.schema.yaml"
        DESTINATION "${FCITX_INSTALL_DATADIR}/rime-data"
        COMPONENT prebuilt-assets
        )

# 预编译 Rime 词库（CI 上由 rime_deployer 生成，见 .github/workflows/build-custom.yml）
# 产物放 usr/share/rime-data/build/ = librime 的 prebuilt_data_dir，
# 启动时先于 user_data/build 加载，实现「安装即可用、免手动部署」。
if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/rime-xinganhua/build/buildinfo.txt")
    install(DIRECTORY "rime-xinganhua/build/"
            DESTINATION "${FCITX_INSTALL_DATADIR}/rime-data/build"
            COMPONENT prebuilt-assets
            )
endif ()
