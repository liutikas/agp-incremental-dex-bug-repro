# Repro for AGP desugaring bug

1. `rm -fr library/build`
2. `./gradlew library:dexBuilderAndroidDeviceTest --no-build-cache --scan`
3. `mv library/src/androidDeviceTest/java/ library/src/androidDeviceTest/kotlin`
4. `./gradlew library:dexBuilderAndroidDeviceTest --no-build-cache --scan`

## Expected

No warnings

## Actual

```
> Task :library:dexBuilderAndroidDeviceTest
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_0/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_1/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_2/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_3/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_4/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_5/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_6/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_7/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_8/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_9/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_10/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_11/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_12/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_13/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_14/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_15/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_16/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_17/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_18/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_19/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_20/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_21/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_22/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_23/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_24/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_25/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_26/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_27/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_28/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_29/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_30/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_31/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_32/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_33/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_34/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_35/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_36/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_37/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_38/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_39/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_40/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_41/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_42/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_43/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_44/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_45/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_46/graph.bin (No such file or directory).
Fall back to non-incremental mode.
Failed to read desugaring graph. Cause: FileNotFoundException, message: /usr/local/google/home/aurimas/Code/temp/multiplatform-library-template-main/library/build/intermediates/desugar_graph/androidDeviceTest/dexBuilderAndroidDeviceTest/out/currentProject/dirs_bucket_47/graph.bin (No such file or directory).
Fall back to non-incremental mode.

BUILD SUCCESSFUL in 1s
20 actionable tasks: 3 executed, 17 up-to-date
```

Two scans:
- https://scans.gradle.com/s/3wkje345yn77s
- https://scans.gradle.com/s/uxcloecxv3pi2
