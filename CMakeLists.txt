cmake_minimum_required(VERSION 4.1)
project(CompileTimeBenchmark CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(metabench.cmake)

set(BENCHMARK_SIZES "[10000, 20000, 50000, 100000, 200000, 500000, 1000000]")

metabench_add_dataset(
    dataset.fun
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_fun.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.mem_fun
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_mem_fun.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.nested_type_with_mem
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_nested_type_with_mem.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.nested_type
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_nested_type.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.template_type
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_template_type.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.type_with_fun
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_type_with_fun.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.type_with_mem
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_type_with_mem.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_dataset(
    dataset.type
    "${CMAKE_CURRENT_SOURCE_DIR}/benchmarks/test_type.cpp.erb"
    ${BENCHMARK_SIZES}
)
metabench_add_chart(
    chart.comparison
    TITLE "Compile Time: Types vs Functions"
    SUBTITLE "Comparison of declaration overhead"
    DATASETS
        dataset.fun
        dataset.mem_fun
        dataset.nested_type_with_mem
        dataset.nested_type
        dataset.template_type
        dataset.type_with_fun
        dataset.type_with_mem
        dataset.type
)

add_custom_target(chart ALL DEPENDS chart.comparison)
