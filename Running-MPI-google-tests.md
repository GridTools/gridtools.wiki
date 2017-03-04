Here a step by step guide on how to write a tests that uses google test to run MPI tests. This is base on the code in [test_halo_exchanbge_ed_all.cpp](https://github.com/eth-cscs/gridtools/blob/master/examples/communication/test_halo_exchange_3D_all.cpp).

1. Include [`../../unit_tests/communication/check_flags.hpp`](https://github.com/eth-cscs/gridtools/blob/master/unit_tests/communication/check_flags.hpp)
2. Include `gtest/gtest.h` regularly
3. Include [`../../unit_tests/communication/device_binding.hpp`](https://github.com/eth-cscs/gridtools/blob/master/unit_tests/communication/device_binding.hpp)
4. Prepare a test as a regular gtest, for instance ([code](https://github.com/eth-cscs/gridtools/blob/master/examples/communication/test_halo_exchange_3D_all.cpp#L683) )

    ```c++
   TEST(Communication, test_halo_exchange_3D_all) {
       bool passed = halo_exchange_3D_all::test(123, 46, 78, 5);
       EXPECT_TRUE(passed);
   }
    ```

5. In the `CMakeLists.txt` you can then add the following
* For host tests (in the particular example):

    ```
    set(ccflags " ${HOST_SPECIFIC_OPTIONS}" )
    set(ldflags " ")
    add_custom_mpi_host_test(all_to_all_halo_3D ${CMAKE_CURRENT_SOURCE_DIR}/../../examples/communication/test_all_to_all_halo_3D.cpp ${ccflags} ${ldflags})```
    ```

* For device tests

    ```
    set(ccflags " ")
    set(ldflags " ")
    add_custom_mpi_gpu_test(cuda_halo_exchange_3D_all ${CMAKE_CURRENT_SOURCE_DIR}/../../examples/communication/test_halo_exchange_3D_all.cu ${ccflags} ${ldflags})
    ```

6. The linking options take care of getting the right version of `googletest` (`-libmpi_gtest_main`) which will collect the results on all the MPI tasks and report a single output value. Each task write the outputs in separate files, and `task0` redirect also to `stdout`.