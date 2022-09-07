# Install

## on Mac

1. Install brew
2. Tap the MongoDB Homebrew Tap

    `brew tap mongodb/brew`

3. Update Hombrew

    `brew update`

4. Install MongoDB

    `brew install mongodb-community@6.0`

5. Run on Mac

    `brew services start mongodb-community@6.0`

6. To stop

    `brew services stop mongodb-community@6.0`

# Trouble Shootings

## Using customized incremental _id

### Scenario

When implementing user registration, I wanted to set _id of each user like YYMMNN where YYMM is the time when the user registers, and NN to be 2 digit number, starting with 00, which increases by each user registering on the same month.
For example, first user who registers on July 2022 would get 220700 as _id. Then the second registered user would get 220701 and so on.

### Approaches

1. Use **Aggregation**.

```JavaScript
export async function createMember(date, member) {
    const baseMemberId = getBaseMemberId(date);
    const memberCollection = db.collection("members");
    const re = new RegExp("^" + baseMemberId);
    console.log(re);
    try {
        const aggregationCursor = memberCollection.aggregate([
            {
                $match: {
                    _id: {
                        $regex: re
                    }
                }
            },
            {
                $count: "member_count"
            },
            {
                $addFields: {
                    ...member,
                    _id: {
                        $concat: [
                            baseMemberId,
                            {
                                $cond: {
                                    if: {
                                        $lt: ["$member_count", 10]
                                    },
                                    then: "0",
                                    else: ""
                                }
                            },
                            {
                                $toString: "$member_count"
                            }
                        ]
                    }
                }
            },
            {
                $unset: "member_count"
            },
            {
                $merge: {
                    into: "members"
                }
            }
        ]);
        await aggregationCursor.next();
    } catch (e) {
        return e;
    }
}
```

The above failed due to MongoDB aggregation pipeline doesn't support 0 document count. [Stack Overflow](https://stackoverflow.com/questions/61047902/mongodb-aggregate-return-count-of-documents-or-0)

2. Use find then count number of documents

```JavaScript
const result = await memberCollection.find(filter).toArray()
result.length // must be number of documents
```

This method seems straight forward and easy. However this approach is neither clear nor neat (has to use projection).

### Solution

Use COLLECTION.count()
```JavaScript
export async function createMember(date, member) {
    const baseMemberId = getBaseMemberId(date);
    const memberCollection = db.collection("members");
    const re = new RegExp("^" + "2208");
    try {
        const filter = {
            _id: {
                $regex: re
            }
        };
        const count = await memberCollection.countDocuments(filter);

        const {insertedId} = await memberCollection.insertOne({
            ...member, _id: baseMemberId + count.toString().padStart(2, "0")
        });

        return insertedId;
    } catch (e) {
        return e;
    }
}
```

# Usages

## Cursor Based Pagination

https://engage.so/blog/a-deep-dive-into-offset-and-cursor-based-pagination-in-mongodb/

## [Atlas Autocomplete](https://www.mongodb.com/developer/products/atlas/building-autocomplete-form-element-atlas-search-javascript/)

## [Views](https://www.mongodb.com/docs/manual/core/views/)

>A MongoDB view is a read-only queryable object whose contents are defined by an aggregation pipeline on other collections or views.
>
>MongoDB does not persist the view contents to disk. A view's content is computed on-demand when a client queries the view.

