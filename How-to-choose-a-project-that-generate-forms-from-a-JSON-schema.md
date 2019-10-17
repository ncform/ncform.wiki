![banner](https://camo.githubusercontent.com/61e8fdd594cf9b4018f703ae72a2d15c47f7dcc5/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343364656562363662636434333f773d37303026683d36393226663d706e6726733d313339313037)

Sarah: "There are a lot of forms for new business system to be developed. Is there a solution that make me to do this task efficiently and happily?"

Oh, I think, configuration development concept should be more suitable, and the community also has some open source projects of this concept.

Sarah: "What is the configuration development concept?"

On, just simply define a JSON configuration data to develop the form.

Sarah: "Great, I am going to search now."

After a while...

Sarah: "There are a lot of them, but which one do I choose?"

Well, let's talk about the selection of configuration concept form development implementation.

---

**1. Document**

This is essential, no documentation, who dares to use it?

**2. Live Playground**
 
It's best to have a super-intuitive, super-image, super-convenient way to show most or all of the features, which might be like this:

![image](https://camo.githubusercontent.com/cade31f6a1dc4d410e66195f009616bea656266e/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343361626534663935396261633f773d39373126683d35323426663d67696626733d333439373033)

**3. Out Of The Box**

It is best to come with a set of commonly used form controls and validation rules to meet most common scenarios, so you don't have to expand too much on your own.

For example, the following components are often used:

![image](https://camo.githubusercontent.com/e92d62c708d02f6245f56cde6624c1d19fa0cf25/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343333633431646133396434303f773d32313826683d32393826663d67696626733d3536343734)

For example, the following verification rules are often used:

![image](https://camo.githubusercontent.com/526f7e26bb3fc4c72fa6ff87906913140d1a4b8b/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343333633431663764356366393f773d36393526683d33353926663d706e6726733d3933363232)

**4. Expansion Ability**

No more components and validation rules can meet all the requirements. So must be **friendly (simple and convenient)** support developers to customize their own form components and validation rules

**5. Support for complex data structures**

A form data structure, in addition to a simple object type with only one level attribute (such as `{name: 'daniel', age: 18}`), many actual scenes might look like this:

```json
{
  "name": {
    "firstName": "daniel",
    "lastname": "xiao"
  }
}
```

It might be like this:

```json
{
  "name": "daniel",
  "hobbies": [
    {
      "id": 1,
      "name": "Coding"
    },
    {
      "id": 2,
      "name": "Singing"
    }
  ]
}
```

Summary: must support for array type, object nested object, object nested array, array items are normal type or object type or array type

**6. Form Control Interaction**

The form controls are not independent, they interact with each other

Here are some representative scenes：

- "Agree to continue" type

![image](https://camo.githubusercontent.com/1623f7842ce93e35ed9279f156b7af1be6af7c64/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343362323439643933633163373f773d35343026683d32373526663d67696626733d3236333533)

![image](https://camo.githubusercontent.com/65f9cd618b4716699ce4e3f2b2024c5be3eaee3c/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343362373166356365303932333f773d37363926683d32383626663d67696626733d3433313033)

- "City Selector" type

![image](https://camo.githubusercontent.com/8b7dc984636e9ca983a2b28dfb8520c145a0847c/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343362386638323932626166393f773d34353626683d31373326663d67696626733d3738343433)

- "Required filling in when more than 18 years old" type

![image](https://camo.githubusercontent.com/6abcbee48dccb3a61aed715d2080167f073b3e2f/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343363636131363034343165623f773d34333026683d32313826663d67696626733d3235353233)

- "Date Comparison" type

![image](https://camo.githubusercontent.com/e905ca0bf254159cbfb32170ceb852118f8f40cf/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343364323765396339376337613f773d34343126683d32303826663d67696626733d3536333030)

- "Full name autofill" type

![image](https://camo.githubusercontent.com/ffb08d35fbe02811b264f95223e59019dd443330/68747470733a2f2f757365722d676f6c642d63646e2e786974752e696f2f323031392f332f332f313639343333633435356232623837333f773d34333226683d31383926663d67696626733d3132383735)

I feel that there are already quite a lot of them. I will not list them one by one.

So, sarah, if the candidate open source project can meet the above mentioned conditions, then it can be used.

Sarah: "Oh, do you have a recommendation?"

Of course. I recommend **ncform**

---

ncform, a nice form development way that generates form UIs and their interactions with just configuration.

Comes with standard components and validation rules, out of the box.

Have powerful control interaction and extension capabilities, do what you want.

Visit the official Github for more information: [https://github.com/ncform/ncform](https://github.com/ncform/ncform)

tags: vue, form, generator, json-schema